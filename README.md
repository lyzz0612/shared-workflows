<div align="center">

<a name="top"></a>

# shared-workflows

按 GitHub OIDC 身份从 [Secret Gate](https://github.com/lyzz0612/deploy-center) 拉取密钥的共享 Action 集合

[![fetch-secrets 自测](https://github.com/lyzz0612/shared-workflows/actions/workflows/selftest.yml/badge.svg)](https://github.com/lyzz0612/shared-workflows/actions/workflows/selftest.yml)

</div>

## 目录

- [fetch-secrets](#fetch-secrets)
- [快速开始](#快速开始)
- [输入](#输入)
- [环境变量命名规则](#环境变量命名规则)
- [权限要求](#权限要求)
- [失败对照表](#失败对照表)
- [接入一个新仓库（两跑节奏）](#接入一个新仓库两跑节奏)
- [本仓库自测](#本仓库自测)

## fetch-secrets

composite action：按当前仓库的 GitHub OIDC 身份走 Secret Gate 两跳认证（`/v1/auth` 换票 → `/v1/export` 导出），把密钥归一化命名后写入当前 job 的 `$GITHUB_ENV`。

- 调用方仓库**不需要配置任何 secret**——身份就是仓库本身，发放与吊销都在 gate 后台完成
- 密钥值先 `add-mask` 再写入，日志里显示 `***`；Step Summary 只列组、key 名与变量名，永不出现值
- 多行值（如 PEM 私钥）用 heredoc 语法写入，内容完整保留
- 撞名两道防线：单次导出归一化后撞名直接失败；同一 job 多次调用时同名不同值拒绝静默覆盖
- 依赖 `bash` / `curl` / `jq`（`ubuntu-latest` 开箱即用）

### 快速开始

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      id-token: write    # 取 OIDC 令牌唯一前提
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: lyzz0612/shared-workflows/fetch-secrets@v1
        with:
          group: cf/r2
      - run: ./deploy.sh    # $CF_R2_ACCESS_KEY_ID 等已在 env
```

需要 aws-cli 风格的变量名时，自己映射一步：

```yaml
      - run: aws s3 cp dist.zip s3://bucket/path
        env:
          AWS_ACCESS_KEY_ID: ${{ env.CF_R2_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ env.CF_R2_SECRET_ACCESS_KEY }}
```

## 输入

| 输入 | 必填 | 默认 | 说明 |
|---|---|---|---|
| `group` | 否 | 空 | 密钥组路径（如 `cf/r2`），只导出该组及子孙；留空导出全部已授权（建议按需收窄暴露面） |
| `gate-url` | 否 | `https://secret-gate.skyup.top` | Secret Gate 服务地址 |
| `audience` | 否 | 等于 `gate-url` | OIDC audience；gate 准入规则按 docs/deploy.md 第 5 节写法即可直接匹配 |

## 环境变量命名规则

`变量名 = 大写( 归一( group + "/" + key ) )`，归一即非 `[A-Z0-9]` 字符一律转 `_`：

| 组 | key | 环境变量名 |
|---|---|---|
| `cf/r2` | `access_key_id` | `CF_R2_ACCESS_KEY_ID` |
| `cf/r2` | `secret_access_key` | `CF_R2_SECRET_ACCESS_KEY` |
| `minigames/prod` | `API_KEY` | `MINIGAMES_PROD_API_KEY` |
| `cf/r2` | `my-key` | `CF_R2_MY_KEY` |

归一折叠可能产生同音异形（如 `cf/prod-r2` 与 `cf/prod/r2`）——撞名时 action 硬失败并点名两个来源，不会静默丢条。同一 job 调两次 action 取不同组时，若出现同名不同值同样硬失败；同名同值视为幂等重取放行。

## 权限要求

调用方 job 必须声明（composite action 不能代声明）：

```yaml
permissions:
  id-token: write
  contents: read
```

## 失败对照表

| 报错 | 含义 | 处理 |
|---|---|---|
| 服务不可达 | `/healthz` 非 200 | 检查地址拼写、gate 部署、反代与证书 |
| 取不到 OIDC 令牌 | job 缺 `id-token: write` | 加权限 |
| 换票 401 | 服务端验签失败 | gate 服务器时间、对 `token.actions.githubusercontent.com` 的出网 |
| 换票 403 | 准入规则没覆盖本仓库 | 后台 github_oidc 实例规则（`event_name` 需含实际触发事件） |
| 换票 429 | 每 IP 每分钟限 1 次 | 稍等重跑 |
| masked=true | 身份是 guest，只拿假值 | 后台「用户」页提级 normal（Summary 里有完整可取清单） |
| 导出 0 条 | 没授权或 group 拼错 | 后台「授权」页授组 |
| 归一撞名 / 覆盖拒绝 | 命名冲突 | 用 `group` 分开取或改 gate 侧命名 |

## 接入一个新仓库（两跑节奏）

1. 消费仓库 job 加 `permissions: id-token: write`，`uses: lyzz0612/shared-workflows/fetch-secrets@v1`（带 `group`）。
2. **首跑预期红**，错误信息即指引：403 = 准入规则没覆盖（后台加规则）；0 条 = 身份已自动登记但没授权（授权页授组）；masked = guest（提级 normal）。
3. gate 后台配完，二跑全绿。

引用固定在 `@v1` 大版本 tag 上；破坏性变更会升 `v2`。

## 本仓库自测

`.github/workflows/selftest.yml`（手动触发）用四个 job 覆盖正/负用例：全链路 + 幂等重取、坏地址、缺 `id-token` 权限、不存在的组。负用例无需 gate 侧配置即可通过；正向用例遵循上面的两跑节奏。

<p align="right">(<a href="#top">返回顶部</a>)</p>
