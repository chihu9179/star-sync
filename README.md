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

改 `.github/workflows/sync-starred.yml` 里的 `cron: '7,22,37,52 * * * *'`。

本仓库保持公开时，Actions 标准运行器免费；如果改成私有，运行时间会占用账号每月的免费计算额度（GitHub Free 每月 $12，约 2000 分钟 Linux）。

## 公有 / 私有仓库互转步骤

### 普通仓库改私有（公开 → 私有）

1. 打开仓库的 Settings → General，滚动到页面最底部 Danger Zone
2. 点「Change visibility / 更改可见性」→ 选「Private / 更改为私人」
3. 按提示确认（可能要再输入仓库名或重新验证密码/通行密钥）
4. 完成后仓库名旁边会出现锁形图标

注意：改私有只隐藏你自己的仓库；别人已有的公开 fork 仍公开，并会脱离你的仓库；Star 数、Watcher 会被清空；免费账户下 GitHub Pages 会下线；公开期间被复制、缓存的内容不会因此消失。

### 普通仓库改公开（私有 → 公开）

1. 同样在 Settings → General → Danger Zone →「更改可见性」
2. 选「Public / 更改为公开」，按提示确认
3. 公开前先检查完整提交历史里有没有密钥、密码、内部资料；公开后所有人都能看到

### Fork 仓库不能直接改可见性

GitHub 规定 Fork 的可见性跟随仓库网络：

- 公开仓库的 Fork 不能单独改私有：先 Settings → Danger Zone →「Leave fork network / 离开分支网络」（不可逆），刷新页面后再按上面步骤改私有
- 私有仓库的 Fork 不能单独改公开：同样要先脱离 Fork 网络，再改公开
- 脱离后不能连回 Fork 网络，也不能再直接向原仓库提 PR

### 改可见性对 star-sync 的影响

- 把某个已镜像的私有仓库改成公开：同步不受影响，程序按仓库描述里的 `Auto mirror` 标记识别
- 公开镜像需遵守原仓库许可证（例如 GPL-3.0 要保留 LICENSE 和来源说明）
- star-sync 本仓库不要改成私有，否则 Actions 运行时间会计入每月免费额度；它没有放任何秘密，保持公开即可
