# 桌面应用更新清单

每个应用在仓库根目录占用一个目录。清单直接取自对应应用的公开稳定版，保留原始字节。

| 应用 | 仓库路径 | Cloudflare 地址 |
| --- | --- | --- |
| [Metra](https://github.com/eyotang/Metra/releases/latest) | `metra/latest.json` | [Metra 更新清单](https://app-update.bensetang.workers.dev/metra/latest.json) |
| [S3 Studio](https://github.com/eyotang/s3studio/releases/latest) | `s3studio/latest.json` | [S3 Studio 更新清单](https://app-update.bensetang.workers.dev/s3studio/latest.json) |

清单只通过各自的应用目录提供。`/` 和 `/latest.json` 均返回 HTTP 404。

## 接入应用

1. 在应用仓库发布稳定版及安装包，生成包含非空字符串 `version` 的 `latest.json`。
2. 由应用的发布流程将该文件原样提交到本仓库的 `<应用名>/latest.json`，推送到 `main`。应用名使用小写字母、数字、连字符或下划线，以字母或数字开头。
3. 如果其他应用先完成了推送，重新拉取最新的 `main`，仅重新应用本次清单变更。内容相同时跳过提交。
4. 在 [Actions](https://github.com/eyotang/app-update/actions/workflows/deploy.yml) 查看部署结果。客户端请求 `https://app-update.bensetang.workers.dev/<应用名>/latest.json`。

## 发布

每次向 `main` 推送都会触发全量部署。任务排队执行，开始时检出最新的 `main`，验证所有应用的清单后统一发布到 Cloudflare Worker `app-update`。上线后逐个检查公网响应的状态码和文件内容。任一清单校验失败都会在上传前终止任务。

在本仓库的 `release` 环境中配置 `CLOUDFLARE_ACCOUNT_ID` 和 `CLOUDFLARE_API_TOKEN`，并允许 `main` 分支部署。各应用仓库只需具有向本仓库提交清单的权限。手动补发时，在 Actions 中选择 `main` 运行部署工作流。
