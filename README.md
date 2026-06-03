# Industrial Agent System 部署说明

面向工业场景的智能体系统，提供大模型接入、基础模型管理、LoRA 微调、RAG 知识增强、知识图谱构建、智能体编排与智能体 API 服务发布能力。项目采用前后端分离架构：

- 后端：Flask API，统一提供 `/api/*` 接口。
- 前端：Vue 3 + Vite，构建后由 Nginx 托管静态资源。
- 运行数据：模型、数据集、训练配置、输出、日志、知识资源和注册表统一放在 runtime 目录。
- 可选依赖：LLaMA-Factory 用于真实微调训练，Neo4j 用于知识图谱落库，OpenAI-compatible LLM 用于图谱表格智能解析。

## 目录结构

```text
backend/                         Flask 后端服务
frontend/                        Vue 3 + Vite 前端
deploy/                          生产部署示例配置
requirements.txt                 Python 依赖
runtime/                         本地默认运行数据目录，生产环境建议放到源码目录外
```

生产环境建议将源码、运行数据、配置和日志分开：

```text
/opt/industrial-agent-system/app          项目源码
/data/industrial-agent-system/runtime     运行数据
/etc/industrial-agent-system/backend.env  后端环境变量
/var/log/nginx/                           Nginx 日志
```

`runtime` 目录会自动创建以下子目录：

```text
base_models/      基础模型
datasets/         上传并转换后的训练数据
configs/          下载、训练、智能体子进程配置
outputs/          微调输出模型
logs/             下载、训练、智能体运行日志
resources/        知识源和提示词资源
resources/knowledge/
resources/prompts/
agents/           智能体相关运行文件
registry.json     系统注册表，记录模型、任务、资源、图谱、智能体等元数据
```

## 推荐部署拓扑

```text
Browser / 主应用
        |
        v
Nginx 80/443
  |-- /                 -> frontend/dist
  |-- /api/*            -> 127.0.0.1:5000 Flask/Gunicorn
                              |
                              |-- runtime 文件系统
                              |-- LLaMA-Factory 训练子进程
                              |-- Agent worker 127.0.0.1:18080-18180
                              |-- Neo4j，可选
                              |-- OpenAI-compatible Graph LLM，可选
```

当前后端使用本地 JSON 注册表和进程内任务跟踪，生产部署建议 Gunicorn 使用 `1` 个 worker，通过线程提供并发。不要直接开启多个 worker，否则模型会话、下载/训练/智能体子进程状态可能在不同进程间不一致。

## 服务器准备

推荐环境：

- Linux x86_64，Ubuntu 22.04/24.04 或同类发行版。
- Python 3.12。
- Node.js 20 LTS 或更高版本。
- Nginx。
- Git。
- 可选：NVIDIA 驱动、CUDA、GPU 版 PyTorch，用于本地模型推理和微调训练。
- 可选：Neo4j 5.x，用于知识图谱同步和可视化查询。

创建部署用户和目录：

```bash
sudo useradd -r -m -d /opt/industrial-agent-system -s /bin/bash agent-system
sudo mkdir -p /opt/industrial-agent-system/app
sudo mkdir -p /data/industrial-agent-system/runtime
sudo mkdir -p /etc/industrial-agent-system
sudo chown -R agent-system:agent-system /opt/industrial-agent-system /data/industrial-agent-system
```

拉取代码：

```bash
sudo -iu agent-system
cd /opt/industrial-agent-system
git clone <your-repo-url> app
cd app
```

## 后端安装

```bash
cd /opt/industrial-agent-system/app
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip setuptools wheel
python -m pip install -r requirements.txt
python -m pip install gunicorn
```

`requirements.txt` 默认安装 CPU 版 PyTorch。若服务器需要 GPU 推理或训练，请按服务器 CUDA 版本安装对应的 PyTorch GPU 轮包，并确认：

```bash
python - <<'PY'
import torch
print("cuda:", torch.cuda.is_available())
print("device_count:", torch.cuda.device_count())
PY
```

LLaMA-Factory 已在 `requirements.txt` 中声明。如使用源码版 LLaMA-Factory，可将 `LLAMAFACTORY_WORKDIR` 指向源码目录，并将 `LLAMAFACTORY_CLI` 设置为绝对路径或可执行命令。

## 前端构建

```bash
cd /opt/industrial-agent-system/app/frontend
npm ci
npm run build
```

构建产物位于：

```text
/opt/industrial-agent-system/app/frontend/dist
```

同源部署时，前端默认通过当前域名请求 `/api/*`，不需要额外修改。若前端静态资源和后端 API 不同域，在构建后修改：

```bash
vim /opt/industrial-agent-system/app/frontend/dist/app-config.js
```

示例：

```js
window.__APP_CONFIG__ = {
  apiBaseUrl: "https://agent-api.example.com",
  microAppName: "industrial-agent-system",
  baseRoute: "/agent-system",
};
```

## 后端环境变量

后端启动时会读取系统环境变量。项目也支持读取源码根目录下的 `.env.local`，但生产环境推荐使用 systemd 的 `EnvironmentFile`。

可从示例文件生成生产配置：

```bash
sudo cp /opt/industrial-agent-system/app/deploy/production.env.example /etc/industrial-agent-system/backend.env
sudo chown root:agent-system /etc/industrial-agent-system/backend.env
sudo chmod 640 /etc/industrial-agent-system/backend.env
sudo vim /etc/industrial-agent-system/backend.env
```

### 基础运行配置

| 配置项 | 默认值 | 是否必配 | 说明 |
| --- | --- | --- | --- |
| `LLM_PLATFORM_RUNTIME_DIR` | `<项目根目录>/runtime` | 生产必配 | 运行数据目录。生产环境建议放到源码目录外，例如 `/data/industrial-agent-system/runtime`。 |
| `AGENT_SYSTEM_CORS_ORIGINS` | `*` | 推荐配置 | 允许访问后端 `/api/*` 的前端来源，多个来源用英文逗号分隔。生产环境不要使用 `*`。 |
| `AGENT_SYSTEM_CORS_SUPPORTS_CREDENTIALS` | `false` | 否 | 是否允许跨域请求携带凭据。只有需要 Cookie/认证凭据时才设为 `true`。 |

### 模型推理配置

| 配置项 | 默认值 | 是否必配 | 说明 |
| --- | --- | --- | --- |
| `MODEL_RUNTIME_FORCE_CPU` | `false` | 否 | 设置为 `1`、`true` 或 `yes` 时强制使用 CPU；否则优先使用可用 GPU。 |
| `MODEL_RUNTIME_MAX_NEW_TOKENS` | `512` | 否 | 默认生成最大 token 数。 |
| `MODEL_RUNTIME_TEMPERATURE` | `0.7` | 否 | 默认采样温度。设为 `0` 时关闭采样。 |
| `MODEL_RUNTIME_TOP_P` | `0.9` | 否 | 默认 nucleus sampling 参数。 |
| `MODEL_RUNTIME_DISABLE_CHAT_TEMPLATE` | 空 | 否 | 设置为 `1`、`true` 或 `yes` 时不使用 tokenizer 的 chat template，直接拼接原始 prompt。 |
| `MODEL_API_TIMEOUT_SECONDS` | `3600` | 否 | OpenAI-compatible API 模型调用超时时间，单位秒。 |

### LLaMA-Factory 训练配置

| 配置项 | 默认值 | 是否必配 | 说明 |
| --- | --- | --- | --- |
| `LLAMAFACTORY_CLI` | `llamafactory-cli` | 否 | 训练命令。可设为绝对路径，例如 `/opt/industrial-agent-system/app/.venv/bin/llamafactory-cli`。当未找到时，后端会尝试 `lmf` 或 `python -m llamafactory.cli`。 |
| `LLAMAFACTORY_WORKDIR` | 项目根目录 | 否 | 执行训练命令时的工作目录。源码安装 LLaMA-Factory 时建议指向 LLaMA-Factory 源码目录。 |

### 智能体服务配置

| 配置项 | 默认值 | 是否必配 | 说明 |
| --- | --- | --- | --- |
| `AGENT_SERVICE_HOST` | `127.0.0.1` | 否 | 智能体 worker 子进程绑定地址。单机部署建议保持 `127.0.0.1`，通过主后端代理调用。 |
| `AGENT_SERVICE_PUBLIC_HOST` | 空 | 推荐配置 | 生成“智能体服务调用地址”时使用的公网域名，例如 `agent-system.example.com`。为空时从请求 Host 推断。 |
| `AGENT_SERVICE_PUBLIC_SCHEME` | 空 | 推荐配置 | 生成“智能体服务调用地址”时使用的协议，例如 `https`。为空时从请求协议推断。 |
| `AGENT_SERVICE_PORT_START` | `18080` | 否 | 智能体 worker 端口池起始端口。 |
| `AGENT_SERVICE_PORT_END` | `18180` | 否 | 智能体 worker 端口池结束端口。需要保证端口范围未被占用。 |
| `AGENT_SERVICE_START_TIMEOUT_SECONDS` | `30` | 否 | 智能体 worker 启动健康检查超时时间，单位秒。 |
| `AGENT_RUN_TIMEOUT_SECONDS` | `3600` | 否 | 智能体单次运行或调用超时时间，单位秒。 |

### 图谱智能解析配置

| 配置项 | 默认值 | 是否必配 | 说明 |
| --- | --- | --- | --- |
| `GRAPH_LLM_API_KEY` | 空 | 否 | 表格图谱解析使用的 OpenAI-compatible LLM API Key。三项 `GRAPH_LLM_*` 配齐后启用 LLM 解析，否则使用本地规则解析。 |
| `GRAPH_LLM_BASE_URL` | 空 | 否 | OpenAI-compatible API 地址。代码会请求 `{GRAPH_LLM_BASE_URL}/chat/completions`，因此通常填写到 `/v1`，例如 `https://api.example.com/v1`。 |
| `GRAPH_LLM_MODEL` | 空 | 否 | 图谱解析模型名称。 |

### Neo4j 配置

| 配置项 | 默认值 | 是否必配 | 说明 |
| --- | --- | --- | --- |
| `NEO4J_URI` | 空 | 否 | Neo4j Bolt 地址，例如 `bolt://127.0.0.1:7687`。 |
| `NEO4J_USERNAME` | 空 | 否 | Neo4j 用户名。 |
| `NEO4J_PASSWORD` | 空 | 否 | Neo4j 密码。 |
| `NEO4J_DATABASE` | 空 | 否 | Neo4j 数据库名。为空时使用 Neo4j 驱动默认数据库，通常是 `neo4j`。 |

### 完整环境变量示例

```bash
LLM_PLATFORM_RUNTIME_DIR=/data/industrial-agent-system/runtime

AGENT_SYSTEM_CORS_ORIGINS=https://agent-system.example.com,https://main-app.example.com
AGENT_SYSTEM_CORS_SUPPORTS_CREDENTIALS=false

MODEL_RUNTIME_FORCE_CPU=false
MODEL_RUNTIME_MAX_NEW_TOKENS=512
MODEL_RUNTIME_TEMPERATURE=0.7
MODEL_RUNTIME_TOP_P=0.9
MODEL_RUNTIME_DISABLE_CHAT_TEMPLATE=false
MODEL_API_TIMEOUT_SECONDS=3600

LLAMAFACTORY_CLI=/opt/industrial-agent-system/app/.venv/bin/llamafactory-cli
LLAMAFACTORY_WORKDIR=/opt/industrial-agent-system/app

AGENT_SERVICE_HOST=127.0.0.1
AGENT_SERVICE_PUBLIC_HOST=agent-system.example.com
AGENT_SERVICE_PUBLIC_SCHEME=https
AGENT_SERVICE_PORT_START=18080
AGENT_SERVICE_PORT_END=18180
AGENT_SERVICE_START_TIMEOUT_SECONDS=30
AGENT_RUN_TIMEOUT_SECONDS=3600

GRAPH_LLM_API_KEY=
GRAPH_LLM_BASE_URL=
GRAPH_LLM_MODEL=

NEO4J_URI=
NEO4J_USERNAME=
NEO4J_PASSWORD=
NEO4J_DATABASE=
```

## 前端配置项

### 运行时配置

文件：`frontend/public/app-config.js`。该文件会被复制到 `frontend/dist/app-config.js`，生产环境可在构建后直接修改。

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `window.__APP_CONFIG__.apiBaseUrl` | `""` | 后端 API 基地址。为空时使用当前域名，请求路径为 `/api/*`。跨域部署时填写后端域名，例如 `https://agent-api.example.com`。 |
| `window.__APP_CONFIG__.microAppName` | `industrial-agent-system` | 微前端子应用名称，用于宿主应用识别。 |
| `window.__APP_CONFIG__.baseRoute` | `""` | 微前端挂载路由，例如 `/agent-system`。当前应用未使用 vue-router，主要用于部署记录和宿主侧约定。 |

### Vite 构建和开发配置

这些配置通过环境变量或 `frontend/.env.*` 文件传入。

| 配置项 | 默认值 | 阶段 | 说明 |
| --- | --- | --- | --- |
| `VITE_PUBLIC_BASE` | `./` | build | Vite 静态资源 base。作为微前端或子路径部署时可按宿主资源路径调整。 |
| `VITE_API_BASE_URL` | 空 | dev/build | 当前端运行时配置 `apiBaseUrl` 为空时的后备 API 基地址。 |
| `VITE_DEV_HOST` | `127.0.0.1` | dev/preview | Vite dev server 和 preview server 绑定地址。 |
| `VITE_DEV_PORT` | `5173` | dev | Vite dev server 端口。 |
| `VITE_DEV_API_PROXY_TARGET` | `http://127.0.0.1:5000` | dev | 开发环境 `/api` 代理目标。 |
| `VITE_PREVIEW_PORT` | `4173` | preview | Vite preview server 端口。 |

## systemd 服务

创建服务文件：

```bash
sudo vim /etc/systemd/system/industrial-agent-system-backend.service
```

内容示例：

```ini
[Unit]
Description=Industrial Agent System Backend
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=agent-system
Group=agent-system
WorkingDirectory=/opt/industrial-agent-system/app
EnvironmentFile=/etc/industrial-agent-system/backend.env
Environment=PYTHONUNBUFFERED=1
Environment=PYTHONIOENCODING=utf-8
ExecStart=/opt/industrial-agent-system/app/.venv/bin/gunicorn --workers 1 --threads 8 --bind 127.0.0.1:5000 --timeout 3600 "backend.app:app"
Restart=always
RestartSec=5
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

启动并设置开机自启：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now industrial-agent-system-backend
sudo systemctl status industrial-agent-system-backend
```

本机健康检查：

```bash
curl http://127.0.0.1:5000/api/health
```

期望返回：

```json
{"status":"ok"}
```

## Nginx 配置

可以以 `deploy/nginx.micro-frontend.conf` 为模板。下面是同源部署示例：

```nginx
server {
    listen 80;
    server_name agent-system.example.com;

    root /opt/industrial-agent-system/app/frontend/dist;
    index index.html;

    client_max_body_size 1024m;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:5000/api/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}
```

微前端跨域加载静态资源时，可在 `location /` 增加：

```nginx
add_header Access-Control-Allow-Origin "*" always;
add_header Access-Control-Allow-Methods "GET,POST,PUT,PATCH,DELETE,OPTIONS" always;
add_header Access-Control-Allow-Headers "*" always;

if ($request_method = OPTIONS) {
    return 204;
}
```

启用配置：

```bash
sudo ln -s /etc/nginx/sites-available/industrial-agent-system.conf /etc/nginx/sites-enabled/industrial-agent-system.conf
sudo nginx -t
sudo systemctl reload nginx
```

公网健康检查：

```bash
curl https://agent-system.example.com/api/health
```

## HTTPS

生产环境建议只暴露 Nginx 的 `80/443`，后端 Flask/Gunicorn 和智能体 worker 端口只监听 `127.0.0.1`。HTTPS 可由企业网关、SLB、Ingress 或 Nginx 证书配置提供。

如果 Nginx 终止 HTTPS，请确保：

- `AGENT_SERVICE_PUBLIC_SCHEME=https`
- `AGENT_SERVICE_PUBLIC_HOST=实际访问域名`
- Nginx 反向代理保留 `X-Forwarded-Proto`

## 端口清单

| 端口 | 默认绑定 | 用途 | 是否需要公网开放 |
| --- | --- | --- | --- |
| `80/443` | Nginx | 前端静态资源和 `/api/*` 入口 | 是 |
| `5000` | `127.0.0.1` | Flask/Gunicorn 后端 | 否 |
| `18080-18180` | `127.0.0.1` | 智能体 worker 子进程端口池 | 否 |
| `7687` | Neo4j | Neo4j Bolt，可选 | 通常否 |

## 数据集格式

微调训练上传文件支持：

- Alpaca JSON / JSONL：`instruction` 和 `output` 必填，`input`、`system`、`history` 可选。
- ShareGPT JSON / JSONL：`conversations` 必填。
- OpenAI Messages JSON / JSONL：`messages` 必填。

系统会为每次训练生成独立的 `dataset_info.json` 和 LLaMA-Factory YAML 配置，并通过：

```bash
llamafactory-cli train <config.yaml>
```

启动训练。

## 运维命令

查看后端日志：

```bash
sudo journalctl -u industrial-agent-system-backend -f
```

查看任务日志：

```bash
sudo -iu agent-system
ls -lah /data/industrial-agent-system/runtime/logs
tail -f /data/industrial-agent-system/runtime/logs/<log-file>
```

查看端口占用：

```bash
ss -lntp | grep -E '(:5000|:18080|:18180|:7687)'
```

重启后端：

```bash
sudo systemctl restart industrial-agent-system-backend
```

重新加载 Nginx：

```bash
sudo nginx -t && sudo systemctl reload nginx
```

## 版本更新流程

```bash
sudo -iu agent-system
cd /opt/industrial-agent-system/app
git pull
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip install gunicorn

cd frontend
npm ci
npm run build

sudo systemctl restart industrial-agent-system-backend
sudo nginx -t && sudo systemctl reload nginx
```

如果没有授权 `agent-system` 用户执行 `sudo`，最后两条命令由运维用户执行。

## 备份与权限

必须备份：

- `/data/industrial-agent-system/runtime/registry.json`
- `/data/industrial-agent-system/runtime/resources/`
- `/data/industrial-agent-system/runtime/configs/`
- 需要保留的模型目录：`base_models/`、`outputs/`

建议按数据规模选择备份策略：

- `registry.json`、资源和配置文件体积小，建议每日备份。
- 模型目录体积大，建议按版本或训练完成事件备份。
- `logs/` 可按审计要求保留，通常不作为核心恢复数据。

权限建议：

```bash
sudo chown -R agent-system:agent-system /data/industrial-agent-system/runtime
sudo chmod -R u+rwX,g+rX,o-rwx /data/industrial-agent-system/runtime
sudo chmod 640 /etc/industrial-agent-system/backend.env
```

`backend.env`、`registry.json` 中可能包含 API Key、模型 API 地址、业务资源信息，请避免放入 Git 仓库。

## 常见问题

### 前端能打开，但接口报错

检查：

```bash
curl http://127.0.0.1:5000/api/health
curl https://agent-system.example.com/api/health
sudo journalctl -u industrial-agent-system-backend -n 200
sudo tail -n 200 /var/log/nginx/error.log
```

同时确认 `frontend/dist/app-config.js` 的 `apiBaseUrl` 与 Nginx `/api/` 代理方式一致。

### 跨域失败

检查：

- `AGENT_SYSTEM_CORS_ORIGINS` 是否包含实际前端来源。
- 前端是否跨域直连后端；同源 Nginx 代理时通常不需要跨域。
- 使用凭据时 `AGENT_SYSTEM_CORS_SUPPORTS_CREDENTIALS=true`，且来源不要配置为 `*`。

### 上传大文件失败

后端上传上限为 1GB，Nginx 需要配置：

```nginx
client_max_body_size 1024m;
```

还需要检查企业网关、SLB、Ingress 是否有更小的上传限制。

### 微调任务启动失败

检查：

```bash
source /opt/industrial-agent-system/app/.venv/bin/activate
which llamafactory-cli
llamafactory-cli version || true
ls -lah /data/industrial-agent-system/runtime/logs
```

同时确认：

- `LLAMAFACTORY_CLI` 指向可执行命令。
- `LLAMAFACTORY_WORKDIR` 存在且 `agent-system` 用户可访问。
- 基础模型路径存在，训练数据格式正确。
- GPU 训练时 PyTorch CUDA 可用。

### 智能体服务启动失败

检查端口池：

```bash
ss -lntp | grep 180
```

如端口不足，扩大：

```bash
AGENT_SERVICE_PORT_START=18080
AGENT_SERVICE_PORT_END=18280
```

然后重启后端服务。

### Neo4j 未连接

检查：

```bash
curl https://agent-system.example.com/api/graph-builder/neo4j/status
```

确认 `NEO4J_URI`、`NEO4J_USERNAME`、`NEO4J_PASSWORD`、`NEO4J_DATABASE` 配置正确，并且后端服务器可以访问 Neo4j Bolt 端口。

## 本地开发

后端：

```bash
python -m flask --app backend.app run --host 127.0.0.1 --port 5000
```

前端：

```bash
cd frontend
npm install
npm run dev
```

打开：

```text
http://127.0.0.1:5173
```
