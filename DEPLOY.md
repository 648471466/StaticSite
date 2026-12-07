# 华夏物遇 · 公开收录版部署说明

本目录是**无分享码、可被搜索引擎抓取**的静态公开镜像，适合免费公共静态托管。
线上完整版（带登录 / 反馈 / 智能客服）仍是：https://huaxia-wuyu.app.workbuddy.host/?sharecode=KJTRJWOLSR

## 本版包含什么

- 412 条内容、三语切换、搜索、分类/地区筛选、详情放大、3D 旋转、形意神解读——全部纯前端，不依赖云端。
- **预渲染**：412 条卡片已写入静态 HTML，搜索引擎即使不执行 JS 也能抓到正文（百度等爬虫友好）。
- **本地客服**：右下角「本站助手」用内置三语知识库离线问答，点击即答，不调用云端 AI。
- **反馈 / 联系**：右下角按钮打开邮件客户端（mailto），收件人预填 648471466@qq.com，跨浏览器通用。
- 所有资源均为本地相对路径，正文不带 `sharecode`，没有 WorkBuddy 云服务脚本。
- `robots.txt` / `sitemap.xml` / canonical / og:url 均指向 `https://www.pinktok.com`。
- 仅登录与 AI 深度问答需前往完整版（顶部横幅与右下角链接）。

## 部署到 Cloudflare Pages（推荐）

1. 打开 https://dash.cloudflare.com → Workers & Pages → Create → Pages → Drag and drop。
2. 把 `public-site` 目录**整个拖入**（约 1043 个文件 / 190 MB；单文件均小于 25 MiB，低于免费版 20,000 文件上限）。
3. 项目名建议 `huaxia-wuyu`，得到地址形如 `https://huaxia-wuyu.pages.dev`。
4. 若浏览器地址不是 `https://www.pinktok.com`，重新运行 `python build_public.py <你的真实地址>` 再上传一次，使 canonical/sitemap 与真实域名一致。
5. 部署后打开 `https://<你的域名>/robots.txt` 与 `/sitemap.xml` 验证均返回 200，且不含 `noindex` / `sharecode`。

> 控制台拖拽上传有 1,000 文件限制时，改用 Wrangler CLI：
> `npx wrangler pages deploy public-site --project-name=huaxia-wuyu`

## 部署到 GitHub Pages

1. 新建公开仓库（例如 `huaxia-wuyu`）。
2. 把 `public-site` 目录内容提交到仓库根目录。
3. Settings → Pages → Source 选 `main` / `root`，保存。
4. 得到 `https://<用户名>.github.io/huaxia-wuyu/` 后，用这个真实地址重新生成本目录，再提交一次。

## 提交搜索引擎收录

- Google Search Console：验证域名 → 站点地图提交 `sitemap.xml` → URL 检查请求编入索引。
- Bing Webmaster Tools：导入 Google 数据或直接提交 sitemap。
- 百度资源搜索平台：若使用国内自定义域名并完成 ICP 备案，收录效果更好；Free Pages / GitHub Pages 域名在百度收录较弱。

## 注意

- 本版**没有账号登录与云端 AI 深度问答**（WorkBuddy 云接口只放行它自己的域名，跨域调用会 403）；这两项在完整版域名上。
- 反馈 / 联系通过访客自己的邮件客户端发送（mailto），不经过本站服务器，也不写云端留资表。
- 写作流程：正文只在 `site/` 维护，改动后重跑 `python build_public.py <域名>`；预渲染与本地增强会自动生成，避免两站内容漂移。
- 不要把 `preview_test.html` 上传到公开目录；本构建已自动排除。
