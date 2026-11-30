# 夜读 · Web 演示站

这是 [night-library（夜读）](https://github.com/rachavip/night-library) 的 **Web 演示站**：把夜读部署后的界面照原样做成一个纯静态页面，给 GitHub 访客和潜在使用者「上手摸一摸」的机会——不用装 Docker、不用部署，打开网页就能翻书架、点书、进阅读器、切主题。

> **声明：本站不提供任何真实服务。** 书架上的书、阅读进度、版本信息全部是内置的演示假数据；扫描书库、格式转换、TTS 朗读、留言板等**服务端能力在静态页面上无法实现**，页面内会明确提示。想看真实运行中的夜读，请访问实际站点：<https://yedu.racha.cc.cd>

## 在线地址

- **演示站**：Cloudflare Pages 托管（绑定本仓库，push 即自动部署）
- **实际站点**：<https://yedu.racha.cc.cd>（真实运行中的夜读）
- **主项目**：<https://github.com/rachavip/night-library>

## 演示站里什么能用、什么是示意

| 功能 | 状态 |
|---|---|
| 书架浏览、搜索、排序、阅读状态/丛书筛选 | ✅ 真实可用（假数据） |
| 书籍详情弹层、阅读状态切换 | ✅ 真实可用（假数据） |
| 阅读器（翻章、调字号、纸面质感） | ✅ 真实可用（演示文本为公版古典短文） |
| 四套主题切换（夜读/纸笺/墨影/青屿） | ✅ 真实可用 |
| 版本徽章与更新弹窗 | ✅ 真实可用（演示快照） |
| 格式转换、TTS 朗读、留言板 | ⚠️ 仅按钮示意，提示「服务端能力，演示站不支持」 |

## 与主项目怎么保持同步

分三层，诚实地说清楚：

1. **皮肤层（配色 / 字体 / 主题变量）— 全自动**。GitHub Actions（demo 仓库根目录的 `.github/workflows/sync.yml`）每天检查主仓库的 `public/css/tokens.css` 和 `version.json`：tokens.css 有变化就自动提交到本仓库，CF Pages 随之自动重新部署；版本号变了就写入 `DEMO_VERSION` 并开一个 issue 提醒人工检查结构同步。
2. **结构层（新功能、新交互）— 自动提醒 + 人工复刻**。脚本复刻不了新功能的交互，收到 issue 后人工更新演示页。
3. **服务端层 — 不适用**。浏览器里没有 Node 服务端，只能标注说明。

## 本地预览

纯静态、零构建，两个文件 + 一个图片就是全部：

```bash
# 任选一种方式
# 1) 直接双击 index.html
# 2) 或起个静态服务
python -m http.server 8000
# 浏览器打开 http://localhost:8000
```

## 部署（Cloudflare Pages）

- Framework preset：**None**
- Build command：**留空**
- Build output directory：**/**（仓库根目录）
- 绑定 demo 仓库 main 分支，Root directory【构建根目录】填 `night-library-demo`，Build watch paths【监视路径】填 `night-library-demo/**`，push 自动部署

## 相关仓库

- 主项目：<https://github.com/rachavip/night-library>
- 本演示站源码：[demo 仓库](https://github.com/rachavip/demo)的 `night-library-demo/` 子目录
