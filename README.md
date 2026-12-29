# star-sync

在 GitHub 上点 Star 后，自动把仓库完整镜像到你自己账号下的私有仓库。工作流每 15 分钟检查一次 Star 列表：没备份过的新建私有仓库再镜像，备份过的上游有新推送才更新。

## 一次性配置

1. **生成令牌**
   - 打开 GitHub 右上角头像 → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token (classic)
   - Note 随便填（例如 `star-sync`），Expiration 按需选（过期后需要重新生成并更新 Secret）
   - 勾选 **repo** 和 **workflow** 两个权限
   - 生成后复制以 `ghp_` 开头的令牌（页面关闭后不再显示）
2. **添加 Secret**
   - 本仓库 Settings → Secrets and variables → Actions → New repository secret
   - Name 填 `SYNC_TOKEN`，Secret 粘贴刚才的令牌，点 Add secret
3. **手动测试一次**
   - 打开本仓库 Actions → Sync Starred Repos → Run workflow
   - 首次运行会把当前已 Star 的全部仓库都备份一遍

## 同步规则

- 目标仓库名优先用原仓库名；如果该名字已被别的项目占用，则用 `所有者-仓库名`
- 私有仓库描述会写 `Auto mirror of 所有者/仓库 (starred backup)` 作为标记
- 同一仓库上游有新推送（pushed_at 变新）才重新克隆同步，没变化就跳过
- 取消 Star 不会删除已经备份的私有仓库
- 单个仓库超过 500MB（MAX_SIZE_KB=500000）会跳过，可改工作流里的值
- 只镜像分支、标签和提交历史；Issues、Wiki、Releases 附件不会同步
- 每次运行最多 4 小时；如果 Star 的仓库特别多，首次运行可能分几次跑完

## 调整频率

改 `.github/workflows/sync-starred.yml` 里的 `cron: '*/15 * * * *'`。

本仓库保持公开时，Actions 标准运行器免费；如果改成私有，运行时间会占用账号每月的免费计算额度（GitHub Free 每月 $12，约 2000 分钟 Linux）。
