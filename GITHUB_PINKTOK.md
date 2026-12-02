# 华夏物遇 · 部署到 www.pinktok.com（GitHub Pages）

本目录已按 `https://www.pinktok.com` 生成，可直接替换你现有的 GitHub Pages 仓库根目录。

## 这个版本包含什么

- **412 条内容全部预渲染进静态 HTML**：搜索引擎即使不执行 JS 也能抓到正文（百度等爬虫友好）。
- 搜索、分类/地区筛选、详情放大、3D 旋转、形意神解读、中英阿三语切换——全部纯前端，不依赖云端。
- 右下角「本站助手」：内置三语知识库离线问答，点击即答（不调用云端 AI）。
- 右下角「反馈 / 联系」：真实 `mailto:` 链接，打开访客自己的邮件客户端，收件人预填 `648471466@qq.com`。
- `robots.txt` / `sitemap.xml` / canonical / og:url 全部指向 `https://www.pinktok.com`，标记为 `index,follow`。
- 没有 `sharecode`、没有 WorkBuddy 云服务脚本，正文可正常被搜索收录。

**不能在本域名实现的**：账号登录、云端同步、云端 AI 深度问答。WorkBuddy 云接口只放行它自己的域名，跨域调用会 403。这些功能保留在完整版（带分享码），页面顶部和右下角有入口跳转。

## 部署步骤

1. **先备份**：在你现有仓库新建分支 `backup-before-huaxia` 并推送，保留原来的极简导航页。
2. 回到主分支，删除根目录旧的 `index.html`、`style.css`、`script.js`。
3. 把本目录（public-site）的**全部内容**复制到仓库根目录（包含隐藏文件 `.nojekyll`、`CNAME`）。
4. 提交并推送：
   ```bash
   git add -A
   git commit -m "Replace with 华夏物遇 public site"
   git push
   ```
5. 确认仓库 Settings → Pages → Custom domain 填的是 `www.pinktok.com`，DNS 已指向 GitHub Pages（当前已是 185.199.108.153 / 185.199.109.153，无需改）。
6. 等待部署完成，访问以下地址应全部返回 200：
   - `https://www.pinktok.com/`
   - `https://www.pinktok.com/robots.txt`
   - `https://www.pinktok.com/sitemap.xml`
   - `https://www.pinktok.com/privacy.html`

## 提交搜索引擎收录

- Google Search Console：验证域名 → 提交 `sitemap.xml` → URL 检查里对首页点「请求编入索引」。
- Bing Webmaster Tools：可直接导入 Google 的数据，或单独提交 sitemap。
- 百度资源搜索平台：`.com` 域名无需备案也能提交，但百度对 GitHub Pages 收录较弱；若追求百度收录，建议后续换到已备案的自有域名。

新站收录通常需要几天到几周，属正常现象。

## 后续内容升级

正文只在项目的 `site/` 目录维护，改动后重新生成即可，不要在 GitHub 上直接改页面：

```bash
python build_public.py https://www.pinktok.com
```

预渲染与本地增强（客服/反馈）会自动生成，避免两个版本内容漂移。生成后把 `public-site` 内容重新推送到仓库。
