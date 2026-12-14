# 4. 故障排查

## 4.1 `text-delta text must be a string`

### 原因
pekpik 网关把 thinking 放进 `delta.content` 数组, pi-ai 期望 string。

### 处理
```bash
sudo -iu dsh
cd /mnt/data/deepseekharness
./scripts/apply-pi-ai-patch.sh
sudo systemctl restart deepseek-harness
```

验证:
```bash
cd /mnt/data/dsh/projects/demo
ds "创建 test.js 打印 123, 然后运行"
```

或在 Web UI 重新发送任务。

### 注意
如果重启后又失败, 检查是否 Web profile 的 pi-ai 文件未打补丁:
```bash
sudo -iu dsh
grep -n "Array.isArray(choice.delta.content)" \
  ~/.dsh/profiles/web/node_modules/@earendil-works/pi-ai/dist/api/openai-completions.js
```

没有输出则重新应用补丁。

## 4.2 `MISSING_CREDENTIAL`

现象:
```text
MISSING_CREDENTIAL: llm-pi-ai: no credential for provider route "pekpik"; its profile resolves PEKPIK_API_KEY
```

检查:
```bash
sudo -iu dsh
grep -n "PEKPIK_API_KEY" ~/.dsh/.credentials.yaml
stat -c "%A %U:%G %n" ~/.dsh/.credentials.yaml ~/.dsh/.env
```

期望:
- `refs` 中存在 `PEKPIK_API_KEY`
- 文件权限 `600`
- 属主 `dsh:dsh`

headless profile 的 credentials 服务是 disabled, 因此 `ds` 脚本会 source `~/.dsh/.env`。

## 4.3 HTTP 422 / `openai_error`

常见触发字段:
- `store:false`
- `reasoning_effort:"medium"`
- `thinkingFormat: deepseek`

当前 profile 配置已规避:
- `compat.supportsStore: false`
- `compat.maxTokensField: max_tokens`
- `reasoningEfforts` 映射:
  - off -> none
  - low -> low
  - medium -> high
  - high -> high
  - xhigh -> xhigh
  - max -> max

如果出现 422, 检查这些字段是否被 UI 或配置覆盖。

## 4.4 Web 401

原因:
- token 过期或错误
- 服务已重启, 旧 token 失效

获取新 URL:
```bash
sudo journalctl -u deepseek-harness --no-pager | grep -o 'http://127.0.0.1:3080/?token=[A-Za-z0-9_-]*' | tail -1
```

## 4.5 Web 无法访问

检查服务:
```bash
sudo systemctl status deepseek-harness
```

检查监听:
```bash
sudo ss -lntp | grep 3080
```

期望:
```text
127.0.0.1:3080
```

如果你在本地电脑访问:
- 必须先开 SSH 隧道
- 隧道命令在本地电脑执行, 不是服务器执行

## 4.6 `ADAPTER_UNAVAILABLE`

如果运行:
```bash
dst run "..."
```

可能遇到:
```text
This adapter validates DSH 0.2.0-rc.2, 0.2.1-rc.2, ...; use dst dsh for another runtime
```

原因:
- dsh-TUI 0.20.0 的 headless CLI adapter 白名单硬编码到 `0.2.1-rc.5`
- 未包含 `0.2.2-rc.2`

处理:
- 使用官方 headless:
```bash
dsh --profile headless --patch ~/.dsh/overlays/pekpik.yml "任务"
```
- 或使用包装脚本:
```bash
ds "任务"
```

## 4.7 CLI 卡住或无输出

- `dsh --profile dsh-tui ...` 是交互式 TUI, 不适合非交互脚本
- 非交互任务应使用 headless 或 `ds`
- 超时可加 `timeout`

## 4.8 会话恢复失败

检查 session id:
```bash
sudo -iu dsh
ls -lt ~/.dsh/sessions | head
```

确认 cwd 一致。headless 恢复要求当前目录与会话记录的工作目录一致。

## 4.9 服务启动失败

```bash
sudo systemctl status deepseek-harness
sudo journalctl -u deepseek-harness -n 100 --no-pager
```

常见检查:
- `/mnt/data` 是否挂载
- `/home/dsh/.dsh` 软链是否有效
- `/mnt/data/dsh/home/.env` 是否存在且权限 600
- Node 24 路径是否正确

## 4.10 Docker socket 风险

本机存在既有问题:
```text
/var/run/docker.sock 权限 666
```

`dsh` 用户可通过 docker 提权到 root。此问题早于本部署存在。

当前部署未修改该配置。如需修复, 需评估对现有生产容器和运维流程的影响。

## 4.11 SSH 公钥认证被拒绝（StrictModes）

现象：其他服务器连本机报公钥错误，`auth.log` 显示：

```text
Authentication refused: bad ownership or modes for directory /home/ubuntu
```

根因：`/home/ubuntu` 被改成组/其他可写（如 `ubuntu:dsh` + `2770`）。

修复：

```bash
sudo chown ubuntu:ubuntu /home/ubuntu
sudo chmod 0755 /home/ubuntu
sudo chmod 0700 /home/ubuntu/.ssh
sudo chmod 0600 /home/ubuntu/.ssh/authorized_keys
sudo sshd -t
```

修复后从其他机器重新测试连接。该问题会让所有 SSH 登录失效，务必避免再次改动家目录权限。

## 4.12 Remote Host 授权过期（ACCOUNT_AUTH_REQUIRED）

### 现象

DSH Web / 手机端无法连接本机 Host，DSH 日志反复出现：

```text
[ds-harness-remote] server control connection failed
{"code":"ACCOUNT_AUTH_REQUIRED","retryable":false,"status":401}

[ds-harness-remote] Host authorization failed. Authorize this Host again
from a Remote client or in Remote settings.
```

### 根因

本机 Relay 是自建 `dsh-remote-server`（`https://dsh.spectracodeai.com`）。
Host 设备的 access token 有效期约 1 小时，refresh token 有效期约 30 天。
如果 DSH 进程在 refresh token 也过期之后才重启，无法自动续期，需要重新授权。

检查凭据文件中的过期时间戳：

```bash
sudo -u dsh cat \
  /home/dsh/.dsh/ds-harness-remote/servers/22c362b08529bf99a3e425b7/host/server-credentials.json \
  | jq '{accessTokenExpiresAt, refreshTokenExpiresAt}'
```

时间戳是毫秒 Unix epoch。

### 修复思路

本 Relay 版本（0.1.0 / 自建）中，`register-owned-role` 要求 Bearer 里放的是
**另一个已授权设备**的 accessToken，不是账号登录 session token；账号登录
session token 走 `/api/v1/devices/register`（非 owned-role）即可重新签发同一
deviceId + 同一 identityKey 的 host token。

修复使用以下顺序：

1. 用 Relay 账号密码调 `/api/v1/auth/login`，取 session token
2. 用该 token 调 `/api/v1/devices/register`，重新注册同一 Host 设备（带
   `clientVersion`、`harnessVersion`，schema 是 `.strict()`，字段不能多也不能少）
3. 把返回的新 `accessToken` / `refreshToken` 写回
   `server-credentials.json`，`authorizationMethod` 保持 `owned_device`
4. 重启 `deepseek-harness`

关键请求示例：

```bash
BODY=$(jq -c '{v:1, device:{deviceId, name, role:"host", platform:"linux",
  identityKey:.publicKey, clientVersion:"0.6.8", harnessVersion:"0.2.2-rc.5"}}'
  /home/dsh/.dsh/ds-harness-remote/servers/22c362b08529bf99a3e425b7/host/device.json)

curl -s -X POST http://127.0.0.1:8080/api/v1/devices/register \
  -H "Authorization: Bearer $ACCOUNT_SESSION_TOKEN" \
  -H 'Content-Type: application/json' \
  -d "$BODY"
```

`clientVersion` 是必填字段（0.6.8），`harnessVersion` 可选。
身份文件 `device.json` + `device.key` 不需要重建。

写回凭据推荐用插件自带的 `ServerCredentialStore.save()`，避免手拼字段名。

### 验证

```bash
sudo systemctl restart deepseek-harness
sleep 10
sudo journalctl -u deepseek-harness --no-pager --since '2 min ago' \
  | grep 'server control connection online'
```

### 相关文件

```text
/home/dsh/.dsh/ds-harness-remote/servers/<server-hash>/host/device.json
/home/dsh/.dsh/ds-harness-remote/servers/<server-hash>/host/device.key
/home/dsh/.dsh/ds-harness-remote/servers/<server-hash>/host/server-credentials.json
/mnt/data/dsh-remote-server/.env
```

凭据文件权限保持 600，属主 dsh。`.env` 里的 Relay 密码不进 Git。
