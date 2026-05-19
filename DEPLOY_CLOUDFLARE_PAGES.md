# Cloudflare Pages 部署说明

## 当前可直接部署的文件

- `index.html`
- `roboverse_motion_prototype.html`
- `site.config.js`
- `RoboVerse-World.mp4`
- `RoboVerse-Set.mp4`
- `RoboVerse-Team.mp4`
- `_headers`
- `_redirects`

## 现在这版为什么可部署

- 页面中的视频引用已改为相对路径：
  - 默认：`./RoboVerse-World.mp4`
  - 默认：`./RoboVerse-Set.mp4`
  - 默认：`./RoboVerse-Team.mp4`
- 不再依赖本地 `127.0.0.1`
- 增加了 `site.config.js`，可以把视频切到外部存储而不改页面源码

## 重要限制

Cloudflare Pages 对单个静态文件有大小限制，当前视频体积如下：

- `RoboVerse-World.mp4`：约 `29.61 MiB`
- `RoboVerse-Set.mp4`：约 `66.68 MiB`
- `RoboVerse-Team.mp4`：约 `23.34 MiB`

这意味着：

- `RoboVerse-Team.mp4` 可以直接放在 Pages
- `RoboVerse-World.mp4` 和 `RoboVerse-Set.mp4` 不适合直接放在 Pages

所以真正稳定的 Cloudflare Pages 方案有两种：

1. 把三个视频都压缩到 `25 MiB` 以下再一起部署
2. 页面放 Pages，视频放 Cloudflare R2 / CDN / 外部对象存储

当前环境里没有可用 `ffmpeg`，所以我已经把页面做成了第 2 种可配置方案。

## Cloudflare Pages 配置

### 如果你直接上传 Git 仓库

- Framework preset：`None`
- Build command：留空
- Build output directory：`/`

### 如果你使用 Direct Upload

- 直接上传当前目录内用于部署的文件即可

## 建议保留的部署目录内容

- `index.html`
- `roboverse_motion_prototype.html`
- `site.config.js`
- `RoboVerse-World.mp4`
- `RoboVerse-Set.mp4`
- `RoboVerse-Team.mp4`
- `_headers`
- `_redirects`

## 不建议一起部署的文件

- `RoboVerse_assets_v1.pdf`
- `RoboVerse_frontend_interaction_v1.md`
- `RoboVerse 全局动画.mp4`

这些不是当前页面运行必需文件，会让上传包更大。

## 访问方式

- 默认根路径会通过 `_redirects` 跳到 `roboverse_motion_prototype.html`
- 如果你更想把主页文件直接改成根入口，后续可以把 `roboverse_motion_prototype.html` 内容直接替换进 `index.html`

## Cloudflare Pages 推荐做法

### 方案 A：视频一起放 Pages

前提：

- 三个视频都压缩到 `25 MiB` 以下

优点：

- 最简单

缺点：

- 你当前有两个视频超限，暂时不能直接这么做

### 方案 B：页面放 Pages，视频放 R2 或 CDN

步骤：

1. 把 `RoboVerse-World.mp4`、`RoboVerse-Set.mp4`、`RoboVerse-Team.mp4` 上传到 Cloudflare R2 或任意 CDN
2. 拿到视频公共前缀地址，例如：
   - `https://cdn.yourdomain.com/roboverse`
3. 修改 `site.config.js`

示例：

```js
window.ROBO_CONFIG = {
  videoBaseUrl: "https://cdn.yourdomain.com/roboverse"
};
```

这样页面会自动读取：

- `https://cdn.yourdomain.com/roboverse/RoboVerse-World.mp4`
- `https://cdn.yourdomain.com/roboverse/RoboVerse-Set.mp4`
- `https://cdn.yourdomain.com/roboverse/RoboVerse-Team.mp4`

优点：

- 最适合当前文件体积
- 页面源码不用再改
- 后续换存储也只改一个配置文件
