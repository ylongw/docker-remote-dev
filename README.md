# Remote Docker Web Service Dev Workflow

适用场景：在远程服务器（NAS / VPS / 云主机）上开发和部署 Web 服务（FastAPI、Flask、Node 等）。

参考项目：`pt-brush`（M-Team PT 刷流 + Web UI）

---

## 项目结构约定

```
my-service/
├── app/                        # 后端源码
├── static/                     # 前端静态文件
├── data/                       # 运行时数据（状态、日志，不入 git）
├── Dockerfile                  # 生产镜像定义
├── docker-compose.yml          # 生产配置（用户唯一入口）
├── docker-compose.override.yml # 开发热重载（加入 .gitignore）
├── docker-compose.override.yml.example  # 示例文件（入 git）
├── requirements.txt
├── .gitignore
└── README.md
```

### .gitignore 必含

```
data/
__pycache__/
*.pyc
.env
docker-compose.override.yml   # 开发覆盖不入 git，只提交 .example
```

---

## 配置理念

**所有用户配置通过环境变量传入，在 `docker-compose.yml` 的 `environment:` 块维护。**

不引入额外的 `config.yaml`，符合 Docker Compose 标准理念：用户只需改一个文件。

```yaml
# docker-compose.yml
services:
  my-service:
    build: .
    container_name: my-service
    restart: unless-stopped
    network_mode: host
    volumes:
      - ./data:/app/data
    environment:
      - TZ=Asia/Shanghai
      - MY_API_KEY=            # 必填
      - MY_HOST=localhost
      - MY_PORT=8080
```

**敏感信息**（API Key、密码）只在远程服务器的 `docker-compose.yml` 里填，本地仓库保持空值，git push 前确认。

---

## 两种运行模式

### 生产模式（对外/给用户用）

代码打包进镜像，用户直接拉起，无需懂代码：

```bash
# 用户操作（只需这一步）
docker compose up -d
```

`docker-compose.override.yml` 不存在时，直接使用 `docker-compose.yml`，干净稳定。

### 开发模式（热重载）

源码 volume mount 进容器，文件改动秒级生效，无需 rebuild：

```yaml
# docker-compose.override.yml（不入 git）
services:
  my-service:
    volumes:
      - ./app:/app/app
      - ./static:/app/static
      - ./data:/app/data
    command: uvicorn app.main:app --host 0.0.0.0 --port 8080 --reload
```

```bash
# 开发时（override 自动合并，无需 -f 参数）
docker compose up -d

# 生产时（跳过 override）
docker compose -f docker-compose.yml up -d
```

---

## 开发流程

### 初始化新项目

```bash
# 1. 本地创建项目
mkdir ~/Documents/dec/my-service && cd my-service
git init

# 2. 推送 GitHub 私有仓库
gh repo create ylongw/my-service --private --source . --remote origin --push

# 3. 同步到远程服务器
rsync -av -e "ssh -p 2782" ./ root@100.89.48.16:/vol1/1000/docker/my-service/ \
  --exclude=data/ --exclude=__pycache__/

# 4. 在服务器上创建 override（不同步回本地）
ssh -p 2782 root@100.89.48.16 "cp /vol1/1000/docker/my-service/docker-compose.override.yml.example \
  /vol1/1000/docker/my-service/docker-compose.override.yml"

# 5. 填入敏感配置（只在服务器上改）
ssh -p 2782 root@100.89.48.16 "nano /vol1/1000/docker/my-service/docker-compose.yml"

# 6. 首次构建启动
ssh -p 2782 root@100.89.48.16 "cd /vol1/1000/docker/my-service && docker compose up -d --build"
```

### 日常需求迭代

```bash
# 1. ssh 进服务器直接改文件（热重载自动生效）
ssh -p 2782 root@100.89.48.16
vim /vol1/1000/docker/my-service/app/main.py
# 保存后 uvicorn 自动重载，无需任何操作

# 2. 验证功能（浏览器 / curl）

# 3. 同步回本地
rsync -av -e "ssh -p 2782" \
  root@100.89.48.16:/vol1/1000/docker/my-service/ \
  ~/Documents/dec/my-service/ \
  --exclude=data/ --exclude=docker-compose.override.yml

# 4. 提交
cd ~/Documents/dec/my-service
git add . && git commit -m "feat: xxx" && git push
```

### 需要重新构建的场景

以下情况需要 `docker compose up -d --build`（非热重载覆盖的变化）：

- 修改了 `requirements.txt`（新增/删除依赖）
- 修改了 `Dockerfile`
- 修改了 `docker-compose.yml` 的 `environment:`

```bash
ssh -p 2782 root@100.89.48.16 "cd /vol1/1000/docker/my-service && docker compose up -d --build"
```

---

## 外网访问：Cloudflare Tunnel

NAS 上已有 `cloudflared` 进程，配置文件：`/root/.cloudflared/nas-relay.yml`

新增服务只需在 `ingress` 块追加一条：

```yaml
# /root/.cloudflared/nas-relay.yml
ingress:
  # ... 现有服务 ...
  - hostname: my-service.ylongwang.top
    service: http://localhost:8080   # 服务端口
  - service: http_status:404
```

```bash
# 重载 cloudflared（不停服）
kill $(pgrep cloudflared)
nohup /usr/local/bin/cloudflared tunnel --config /root/.cloudflared/nas-relay.yml run \
  > /root/.cloudflared/cloudflared.log 2>&1 &
```

**注意：新增端口前必须先确认端口未被占用：**

```bash
ss -tlnp | grep <port>
```

---

## Dockerfile 模板

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -i https://pypi.tuna.tsinghua.edu.cn/simple -r requirements.txt

COPY app/ ./app/
COPY static/ ./static/

RUN mkdir -p /app/data

EXPOSE 8080

CMD ["sh", "-c", "uvicorn app.main:app --host 0.0.0.0 --port ${WEB_PORT:-8080}"]
```

---

## 常用命令速查

```bash
# 查看日志
docker logs my-service --tail 50 -f

# 重启（不重建）
docker compose restart

# 重建（依赖/Dockerfile 变更后）
docker compose up -d --build

# 进容器 debug
docker exec -it my-service bash

# 查看端口占用
ss -tlnp | grep -E '8[0-9]{3}'

# 查看所有容器
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

---

## 注意事项

- **端口冲突**：新服务上线前必须 `ss -tlnp` 确认目标端口空闲，绝不抢占现有服务端口
- **敏感信息**：API Key / 密码只填在服务器的 `docker-compose.yml`，本地仓库保持空值
- **暂停状态**：容器重启后内存状态重置（如 brush_paused），持久暂停用环境变量 `BRUSH_ENABLED=false`
- **pip 镜像**：NAS 直连 PyPI 不稳定，Dockerfile 统一用清华镜像 `https://pypi.tuna.tsinghua.edu.cn/simple`
- **网络模式**：NAS 上容器用 `network_mode: host` 直连本机其他服务（如 Transmission），无需端口映射
