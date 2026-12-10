`breeze`是一个极简的hugo主题，代码修改自[AIOVTUE](https://github.com/AIOVTUE)的[hugo-theme-asimple](https://github.com/AIOVTUE/hugo-theme-asimple)，`asimple`主题又参考了[Innei](https://github.com/Innei)的[Shiro](https://github.com/Innei/Shiro)主题，感谢两位老师的开源

我主要做的是对`asimple`主题进行了进一步的精简，砍掉了一些不必要的功能，以及修复了存在的bug，并对排版，项目结构，视觉效果进行了一些优化

示例站：<https://newgala.tech/>

![breeze 主题首页预览](images/demo-homepage.png)

### 项目结构

本仓库只包含主题本身（`layouts` / `assets` / `images` 等），站点配置与内容在站点仓库中维护，主题通过 Git 子模块引入；`exampleSite` 里另附了一套可直接使用的站点配置与 Vercel 部署模板。

```
hugo-theme-breeze/
├── hugo.toml              # 主题模块声明（要求 Hugo Extended 0.146.0+）
├── assets/                # CSS / JS（由 Hugo Pipes 打包）
├── layouts/               # 模板与 partials
├── images/                # README上的首页预览图等，不参与 Hugo 构建
├── exampleSite/           # 示例站点，仅用于预览主题
│   ├── hugo.toml          # 站点配置示例（菜单、Hero、Twikoo、首页、搜索等）
│   ├── content/           # 示例文章与页面
│   ├── data/friends.yaml  # 友链分组与链接
│   ├── static/            # 示例站图片等静态资源
│   ├── package.json       # npm 脚本（npm run build）
│   ├── vercel.json        # Vercel 部署配置
│   └── scripts/build.sh   # CI 构建脚本（固定 Hugo 版本、处理预览 URL）
└── README.md
```

### 部署教程

#### 第一步：克隆主题到临时目录

只是为了拿 `exampleSite` 里的配置和内容，不在这个临时目录里建站

```bash
git clone https://github.com/newgala22/hugo-theme-breeze.git /tmp/breeze-src
```

#### 第二步：新建站点目录并复制示例站内容

```bash
mkdir my-blog && cd my-blog
cp -r /tmp/breeze-src/exampleSite/hugo.toml /tmp/breeze-src/exampleSite/content /tmp/breeze-src/exampleSite/data /tmp/breeze-src/exampleSite/static /tmp/breeze-src/exampleSite/package.json /tmp/breeze-src/exampleSite/vercel.json /tmp/breeze-src/exampleSite/scripts .
```

除内容外，`package.json`、`vercel.json`、`scripts/build.sh` 也一并复制到站点根目录，站点建好就具备直接部署到 Vercel 的条件。

#### 第三步：初始化站点仓库并引入主题子模块

```bash
git init
git submodule add https://github.com/newgala22/hugo-theme-breeze.git themes/breeze
git commit -m "chore: init site with breeze theme"
```

#### 第四步：清理临时目录

```bash
rm -rf /tmp/breeze-src
```

完成后 `hugo server -D` 即可预览，再按需修改 `hugo.toml` 中的 `baseURL`、`title`、头像等。

主题的内容目录名是固定的：文章放 `content/posts/`，关于页 `content/about/`，归档 `content/archives/`，友链 `content/friends/` 并在 `data/friends.yaml` 里填链接。

#### 同步主题更新

站点仓库只记录子模块指向的提交，主题有更新时需手动同步：

```bash
git submodule update --remote themes/breeze
git add themes/breeze
git commit -m "chore: bump breeze theme"
```

***

#### 主要配置

| 配置项       | 位置                                        | 说明                              |
| --------- | ----------------------------------------- | ------------------------------- |
| 站点信息 / 菜单 | `hugo.toml` → `[params]`、`[[menus.main]]` | 标题、头像、导航                        |
| Twikoo 评论 | `[params.twikoo]`                         | `envId` 为评论服务地址，全站共用            |
| 友链列表      | `data/friends.yaml`                       | 分组与链接数据                         |
| 动态分页      | `[params.thoughts]`                       | `initial_count` / `load_batch`  |
| 加载动画      | `[params.loader]`                         | `min_duration` / `max_duration` |
| 站内搜索      | `[params.search]`                         | 检索 `posts`、`thoughts` 等 section |
| 一言        | `[params.hitokoto]`                       | 可配置类型、刷新间隔                      |
| 页脚        | `[params.footer]`                         | ICP、版权、生命计时                     |

部署前请将 `hugo.toml` 顶部的 `baseURL` 改为你的正式域名。

#### 部署

示例站自带一套可直接用的 Vercel 部署模板，上一步会一起复制到站点根目录：

| 文件                 | 作用                                                                                |
| ------------------ | --------------------------------------------------------------------------------- |
| `package.json`     | `npm run build` → `bash scripts/build.sh`                                         |
| `scripts/build.sh` | 按 `HUGO_VERSION` 安装 Hugo，预览部署时用 `VERCEL_URL` 覆盖 `baseURL`，最后 `hugo --minify --gc` |
| `vercel.json`      | 构建命令、输出目录 `public`、`installCommand` 拉取子模块、安全与缓存响应头、`HUGO_VERSION` 等环境变量           |

在 Vercel 导入站点仓库即可，无需额外配置。`HUGO_VERSION` 同时出现在 `vercel.json` 的 `env` 和 `scripts/build.sh` 的默认值里，升级 Hugo 时两处需保持一致。

部署前把 `hugo.toml` 顶部的 `baseURL` 改成正式域名；预览部署会自动使用 `VERCEL_URL`，不需要改。

Netlify、Cloudflare Pages 需要自行添加对应配置文件，构建命令用 `npm run build`、输出目录 `public` 即可（`build.sh` 已内置这两个平台的环境变量判断）。
