# 博客维护手册

个人博客的源码。基于 Hexo 8 和 Butterfly 主题,通过 GitHub Actions 发布到 GitHub Pages。

- 线上地址:https://sofar-3rd.github.io/emiya.github.io
- 仓库:git@github.com:sofar-3rd/emiya.github.io.git

## 目录结构

```
source/_posts/              文章,每篇一个 .md,同名文件夹放配图
source/about/ 等            独立页面(关于、作品集、标签、分类)
source/img/                 站点图片(首页背景、头像、favicon)
scaffolds/                  hexo new 用的模板
_config.yml                 Hexo 主配置
_config.butterfly.yml       主题配置
.github/workflows/pages.yml 自动部署
```

## 一、本地初始化

需要 Node.js 22,和 CI 保持一致。

```bash
node -v                      # 确认是 v22.x
git clone git@github.com:sofar-3rd/emiya.github.io.git
cd emiya.github.io
npm ci                       # 严格按 package-lock.json 安装
npm run server               # 启动预览,访问 http://localhost:4000
```

日常不要用 `npm install`,它可能会改动 `package-lock.json`。

## 二、写文章

```bash
npx hexo new "文章标题"
```

会在 `source/_posts/` 下生成 `文章标题.md`,以及同名文件夹(用来放图片)。模板里没有 `categories`,需要自己加上。front-matter 示例:

```yaml
---
title: 文章标题
date: 2026-12-02 10:00:00
categories:
  - 技术
tags:
  - hexo
---
```

配图放进同名文件夹,正文里直接写文件名:

```markdown
![说明](图片.png)
```

### 草稿

```bash
npx hexo new draft "草稿标题"      # 生成到 source/_drafts/
npx hexo server --draft           # 预览时包含草稿
npx hexo publish draft "草稿标题"  # 移到 source/_posts/,变成正式文章
```

## 三、发布

```bash
git add .
git commit -m "feat: 新增《文章标题》"
git push origin main
```

push 到 `main` 后,GitHub Actions 会自动执行 `npm ci`、`npx hexo generate`,然后部署到 Pages。到仓库的 Actions 页面看进度,一般一两分钟。

- 手动重新部署:Actions → Deploy Hexo to GitHub Pages → Run workflow
- 首次使用前确认:仓库 Settings → Pages → Build and deployment 的 Source 选的是 GitHub Actions
- 不需要执行 `hexo deploy`。`_config.yml` 里 `deploy.type` 为空,部署完全由 Actions 负责。本地的 `public/` 只用来预览,已被 `.gitignore` 忽略。

## 四、常用配置

| 想改什么 | 文件 | 字段 |
| --- | --- | --- |
| 站点标题、副标题、作者、语言 | `_config.yml` | `title`、`subtitle`、`author`、`language` |
| 站点地址 | `_config.yml` | `url`,换域名或仓库名时改 |
| 日期格式 | `_config.yml` | `date_format` |
| 每页文章数 | `_config.yml` | `per_page` |
| 文章默认分类 | `_config.yml` | `default_category` |
| 导航菜单 | `_config.butterfly.yml` | `menu` |
| 首页背景图 | `_config.butterfly.yml` | `index_img`,图片放在 `source/img/` |
| 头像 | `_config.butterfly.yml` | `avatar.img` |
| 主题色 | `_config.butterfly.yml` | `theme_color` |
| 代码块样式 | `_config.butterfly.yml` | `code_blocks` |
| 文章目录 | `_config.butterfly.yml` | `toc.post` |
| 搜索 | `_config.butterfly.yml` | `search.use`,当前为 `local_search` |
| 评论 | `_config.butterfly.yml` | `comments.use`,当前为空,即未开启 |
| 版权声明 | `_config.butterfly.yml` | `post_copyright` |

改完保存后,本地 `npm run server` 会自动刷新。

## 五、常见问题

**线上样式或图片丢失**
检查 `_config.yml` 的 `url`。仓库地址是 `用户名.github.io/项目名` 形式时,`url` 要带上 `/项目名`,Hexo 会据此生成资源路径。当前的 `url` 已经是 `https://sofar-3rd.github.io/emiya.github.io`,不要删掉末尾的路径。

**本地页面没有更新**
```bash
npm run clean && npm run server
```

**文章里的图片不显示**
确认图片和文章同名文件夹里,并且正文引用的是文件名,不要写本地绝对路径。

**Actions 部署失败**
进入 Actions 页面,点开失败的步骤看日志。常见原因是改了依赖但没有提交 `package-lock.json`,导致 `npm ci` 报错。

**`db.json` 和 `public/` 要不要提交**
不用。两者都在 `.gitignore` 里,是 Hexo 自动生成的缓存和产物。

## 六、换电脑

源码和配置都在 git 里。换电脑后只需要重新做第一节的初始化,`node_modules/` 和 `public/` 不用拷贝。
