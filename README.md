# demo · 各项目 Web 演示站合集

这个仓库统一收纳各个项目的 Web 演示站（已收录：夜读 https://ye-du.pages.dev 、盘仓 https://panvault.pages.dev ）：**一个子文件夹 = 一个演示站**，各自独立部署在 Cloudflare Pages 上，更新互不干扰。

## 目前收录

| 子目录 | 项目 | 说明 | 在线地址 |
|---|---|---|---|
| [night-library-demo/](night-library-demo/) | [夜读 night-library](https://github.com/rachavip/night-library) | 仿真实界面的交互演示（书架 / 详情 / 阅读器 / 主题切换），数据为演示假数据 | [https://ye-du.pages.dev](https://ye-du.pages.dev) |
| [panvault-demo/](panvault-demo/) | [盘仓 PanVault](https://github.com/rachavip/PanVault) | 卡通弹簧 8 步交互向导 + 云端备份单独演示，50 条纯虚构假数据，双模式切换 / 自动播放 | [https://panvault.pages.dev](https://panvault.pages.dev) |

> 以后有新项目的演示站，往下一节照步骤加即可。

## 目录怎么互不干扰

每个演示站在 Cloudflare Pages 上是**独立的项目**，靠两个设置隔开：

- **Root directory**【构建根目录】：指向自己的子文件夹（如 `night-library-demo`）
- **Build watch paths**【监视路径】：只监视自己的文件夹（如 `night-library-demo/**`）

效果：改 `xunlei-demo` 推送后，夜读演示站不会重新部署；反之亦然。

仓库里的 `.github/workflows/sync.yml` 是 `night-library-demo` 的自动同步机器人：每天检查主项目 `night-library` 的皮肤（tokens.css）与版本号，有变化自动提交并触发重新部署，版本更新时会开 issue 提醒人工检查。

## 以后添加新演示站的步骤

1. 本地新建子文件夹（例如 `xunlei-demo/`），放入网页文件
2. `git add` + `git commit` + `git push` 推到本仓库
3. 在 Cloudflare Pages 新建一个项目，Root directory 和 Build watch paths 都指向它
4. 回到这里加一行收录记录
