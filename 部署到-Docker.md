# 在Docker中使用 ClewdR 两种配置方式，**请选择其中一种**，不要混用：

1. **环境变量配置方式**：通过环境变量直接传递配置参数
2. **TOML 文件配置方式**：通过挂载配置文件的方式管理配置

## 方式一：通过环境变量配置（首选，尤其在key不多的情况下）

创建一个名为 `docker-compose.yml` 的文件，内容如下：

```yaml
---
services:
  clewdr:
    image: ghcr.io/xerxes-2/clewdr:latest
    container_name: clewdr
    hostname: clewdr
    environment:
      - CLEWDR_ADMIN_PASSWORD="前端访问密码"      # 设置前端登录密码
      - CLEWDR_PASSWORD="Clewdr APIKEY"      # 设置 API 访问秘钥
      - CLEWDR_COOKIE_ARRAY=[[COOKIE 1],[COOKIE 2]]  # Claude Cookie，可添加多个
      - CLEWDR_GEMINI_KEYS=[[GEMINI KEY 1],[GEMINI KEY 2]] # Gemini API 密钥，可添加多个
      - CLEWDR_MAX_RETRIES=10              # API 调用失败时的重试次数
      - CLEWDR_PROXY=你的代理地址,例(http://127.0.0.1:7890) # 代理服务器地址（如需使用，如不需要则注释或者删除这个环境变量）
      - CLEWDR_CACHE_RESPONSE=0            # 缓存并发数，0 表示不启用缓存
    network_mode: host                     # 使用主机网络模式
    restart: unless-stopped                # 容器停止后自动重启
```

使用以下命令启动服务：

```bash
docker compose up -d
```

### Docker Run 一键命令

如果你不想使用 Docker Compose，也可以使用以下 Docker Run 命令直接启动：

```bash
docker run -d \
  --name clewdr \
  --hostname clewdr \
  --network host \
  --restart unless-stopped \
  -e CLEWDR_ADMIN_PASSWORD="前端访问密码" \
  -e CLEWDR_PASSWORD="Clewdr APIKEY" \
  -e CLEWDR_COOKIE_ARRAY=[[COOKIE 1],[COOKIE 2]] \
  -e CLEWDR_GEMINI_KEYS=[[GEMINI KEY 1],[GEMINI KEY 2]] \
  -e CLEWDR_MAX_RETRIES=10 \
  -e CLEWDR_PROXY="你的代理地址,例(http://127.0.0.1:7890)" \
  -e CLEWDR_CACHE_RESPONSE=0 \
  ghcr.io/xerxes-2/clewdr:latest
```
## 整体变量说明

- **CLEWDR_ADMIN_PASSWORD / admin_password**: 前端管理界面的登录密码
- **CLEWDR_PASSWORD / password**: API 访问密钥，用于API访问鉴权
- **CLEWDR_PROXY / proxy**: 代理服务器地址，用于访问 Gemini API
- **CLEWDR_MAX_RETRIES / max_retries**: API 调用失败时的重试次数
- **CLEWDR_CACHE_RESPONSE / cache_response**: 缓存并发数，0 表示不启用缓存

### 秘钥部分
- **CLEWDR_COOKIE_ARRAY / cookie_array**: Claude Cookie 可配置多个实现轮询
- **CLEWDR_GEMINI_KEYS / gemini_keys**: Gemini API 密钥，可配置多个实现轮询

### 可选参数
- **CLEWDR_IP / ip**: 监听地址，默认0.0.0.0（无需修改）
- **CLEWDR_PORT / port**: 监听端口，默认8484（视情况修改）

## 方式二：通过 TOML 文件配置（备选，有大量的Key需要轮询，需自行生成toml格式Key变量）

### 步骤 1：创建配置文件

首先，创建一个 `clewdr.toml` 文件，内容如下：

```toml
wasted_cookie = []
ip = "0.0.0.0"
port = 8484
check_update = true
auto_update = false
password = "API秘钥"
admin_password = "前端管理密码"
proxy = "代理proxy"
max_retries = 5
preserve_chats = false
web_search = false
cache_response = 0
not_hash_system = false
not_hash_last_n = 0
skip_first_warning = false
skip_second_warning = false
skip_restricted = false
skip_non_pro = false
skip_rate_limit = true
skip_normal_pro = false
use_real_roles = true
custom_prompt = ""
padtxt_len = 4000

[vertex]
# 配置示例
# Claude Pro Cookie 配置
[[cookie_array]]
cookie = "Claude Pro Cookie 1" # 第一个 Claude Pro Cookie

# Claude Pro Cookie 配置
[[cookie_array]]
cookie = "Claude Pro Cookie 2" # 第二个 Claude Pro Cookie(可选，没有则删除)

# 多 Gemini key 配置
[[gemini_keys]]
key = "GEMINI KEY 1"           # 第一个 Gemini API 密钥

[[gemini_keys]]
key = "GEMINI KEY 2"           # 第二个 Gemini API 密钥(可选，没有则删除)
```

### 步骤 2：创建 Docker Compose 文件

创建一个名为 `docker-compose.yml` 的文件，内容如下：

```yaml
---
services:
  clewdr:
    image: ghcr.io/xerxes-2/clewdr:latest
    container_name: clewdr
    hostname: clewdr
    volumes:
      - ./clewdr.toml:/app/clewdr.toml    # 挂载配置文件到容器内
    network_mode: host                    # 使用主机网络模式
    restart: unless-stopped
```

使用以下命令启动服务 ( 注意 `clewdr.toml` 和 `docker-compose.yml` 文件在一个目录当中 ) ：

```bash
docker compose up -d
```

## 注意！使用toml格式，最好复制所给示例修改`""`内的Cookie或者Key

## 注意事项

1. 请选择**环境变量配置**或**TOML 文件配置**中的一种方式，不要混合使用，以避免配置冲突
2. 默认情况下，服务将在 8484 端口运行，并且监听0.0.0.0


## 访问服务

部署完成后，可以通过 `http://服务器IP:8484` 访问 Clewdr 服务的前端界面 ( 注意防火墙放行对应端口 )。

如果你在本地部署，则可以通过 `http://localhost:8484` 访问。

## 更新容器

移动到docker-compose.yml文件所在目录输入
```bash
docker compose up -d --pull always
```