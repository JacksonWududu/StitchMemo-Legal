# 针间 · StitchMemo

隐私政策和使用条款的独立静态站点。英文是默认语言，简体中文位于 `zh-Hans/`。所有页面均可直接打开，无需安装依赖、运行构建或启用 JavaScript。

| 语言 | 首页 | 隐私政策 | 使用条款 |
| --- | --- | --- | --- |
| English | [Home](index.html) | [Privacy Policy](privacy/index.html) | [Terms of Use](terms/index.html) |
| 简体中文 | [首页](zh-Hans/index.html) | [隐私政策](zh-Hans/privacy/index.html) | [使用条款](zh-Hans/terms/index.html) |

## 发布到 GitHub Pages

1. 在自己的 GitHub 账号下创建空的公开仓库，例如 `StitchMemo-Legal`。保留空仓库，避免额外生成 README、许可或忽略文件。
2. 在本项目根目录的终端运行以下命令。运行前将 `REPOSITORY_URL` 替换为 GitHub 仓库页提供的 HTTPS 或 SSH 地址。

   ```sh
   git remote add origin REPOSITORY_URL
   git push -u origin main
   ```

3. 进入仓库的 **Settings → Pages**，在 **Build and deployment** 中选择 **Deploy from a branch**，指定 `main` 和 `/(root)`，然后保存。根目录的 `.nojekyll` 文件让 GitHub 直接提供静态文件。详见 [GitHub Pages 发布来源设置](https://docs.github.com/zh/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)。
4. 部署完成后，从 **Settings → Pages** 复制站点首页地址，保留末尾的斜杠。在该地址后追加下表中的路径，用未登录的浏览器核对四个链接和语言切换。

| 语言 | 隐私政策路径 | 使用条款路径 |
| --- | --- | --- |
| English | `privacy/` | `terms/` |
| 简体中文 | `zh-Hans/privacy/` | `zh-Hans/terms/` |

## 上架与维护

- 在 App Store Connect 的对应本地化中填写已验证的隐私政策网址。核对 App 内设置、订阅购买页及商店描述中的链接，参阅 [Apple 的订阅说明](https://developer.apple.com/app-store/subscriptions/)和 [App 审核指南 5.1.1](https://developer.apple.com/app-store/review/guidelines/#data-collection-and-storage)。
- 使用条款补充说明作品、藏家版权益和订阅管理，软件许可沿用 [Apple 标准最终用户许可协议](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/)。
- 发布前请核对最终版本的数据处理方式、支持邮件保留规则、开发者信息和商品配置。若功能或条款有变化，请同步更新中英文正文和页面中的日期。
- 页面共用 `assets/site.css`。针线标志、亚麻背景和布偶猫绣作均存放在 `assets/`，站点没有外部字体、分析脚本或广告。
