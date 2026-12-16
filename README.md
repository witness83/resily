# Resily 网站

纯静态站点：**无 JavaScript、无 Cookie、无第三方请求、无外部字体**。整个 `web/` 目录就是站点根目录。

## 页面

| 文件 | 用途 |
|---|---|
| [index.html](index.html) | 中文首页（App Store 的 Marketing URL） |
| [en/index.html](en/index.html) | English homepage |
| [privacy.html](privacy.html) | 中英双语隐私政策 |
| [support.html](support.html) | 中英双语支持页 |
| [en/privacy.html](en/privacy.html) | English privacy policy |
| [en/support.html](en/support.html) | English support page |
| `assets/` | CSS、应用图标、App 截图 |

根目录的隐私政策和支持页是**中英双语**；`en/` 下是英文单语版。如果 App Store Connect 只允许填一个隐私政策 URL，用 `/privacy.html`；如果按语言分开填，英文用 `/en/privacy.html`。

## 本地预览

```bash
python3 -m http.server 8000 --directory web
# 打开 http://localhost:8000/
```

## 部署

任选一种静态托管即可，必须使用 HTTPS：

- **Cloudflare Pages**：连接仓库，Build command 留空，Output directory 填 `web`
- **Netlify**：Base directory 填 `web`，Publish directory 填 `.`
- **GitHub Pages**：把 `web/` 目录作为站点根目录发布（用 Actions 或单独仓库）

## 部署后填进 App Store Connect

把 `<你的域名>` 换成实际域名：

| 字段 | 值 |
|---|---|
| Privacy Policy URL（中文 / 通用） | `https://<你的域名>/privacy.html` |
| Privacy Policy URL（English） | `https://<你的域名>/en/privacy.html` |
| Support URL（中文） | `https://<你的域名>/support.html` |
| Support URL（English） | `https://<你的域名>/en/support.html` |
| Marketing URL（简体中文） | `https://<你的域名>/` |
| Marketing URL（English） | `https://<你的域名>/en/` |

其他固定信息：

- App Store ID：`6847486183`
- App Store 链接：`https://apps.apple.com/app/id6847486183`
- 联系邮箱：`witness83_apple@126.com`

## 注意

- 站点没有分析工具；如果以后加了统计脚本或第三方嵌入，需要同步更新 `privacy.html`。
- 截图来自 UI 测试的演示数据（`web/assets/zh-*.png`、`en-*.png`）。界面改动后需要重新采集和替换。
- 隐私政策里已写明：任务数据只保存在本机；免费版由 Google AdMob 提供广告，Pro 买断后去广告；网站托管服务可能有常规访问日志；联系邮箱只用于回复。当前版本已接入 Google UMP 同意流程和 ATT；App Store 的 App 隐私问卷必须同步填写 AdMob 数据，不能选 Data Not Collected。接入 UMP 后仍需在 AdMob 后台配置 Privacy & Messaging 同意消息。
- Facebook/微信等聊天窗口分享时，页面可能显示默认标题和描述；如果需要自定义分享图，再加 `og:image`（需要绝对 URL）。
- 免费版含横幅广告、最多 3 个任务（含已归档）；Pro 为一次性买断。应用内的 AdMob 测试 ID / Pro 商品配置见 `docs/appstore/metadata.md`。
