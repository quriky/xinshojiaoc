# RanClaw 帮助中心

这是一个纯 HTML / CSS / JavaScript 的静态 H5 项目，不需要后端或构建工具，可直接部署到 GitHub Pages。

## 文件结构

```text
ranclaw-help-center/
├─ index.html                 # 网站首页与四个板块
├─ README.md                  # 部署和维护说明
└─ assets/
   ├─ css/style.css           # 全站样式与响应式布局
   ├─ js/content.js           # 文章、版本和下载链接数据
   ├─ js/app.js               # 页面交互
   └─ videos/                 # 后续放入4个功能介绍视频
```

## 上传 GitHub Pages

1. 新建一个 GitHub 仓库。
2. 将本项目文件夹中的全部内容上传到仓库根目录，确保 `index.html` 位于根目录。
3. 打开仓库 `Settings` → `Pages`。
4. 在 `Build and deployment` 中选择 `Deploy from a branch`。
5. Branch 选择 `main`，目录选择 `/ (root)`，保存。
6. 等待 GitHub 生成访问地址。

## 配置 1.6.5 下载地址

打开 `assets/js/content.js`，在 `downloads` 中把三个 `url: ''` 替换成正式下载链接。页面的“下载”和“复制链接”按钮会自动生效。

## 后续添加视频

把视频文件放入 `assets/videos/`。然后在 `content.js` 对应功能文章中，将视频占位区域替换为 HTML5 `<video controls>` 标签即可。建议使用 MP4（H.264）以获得较好的浏览器兼容性。较大的视频不建议直接提交 GitHub，可改用视频平台或对象存储链接。

## 后续添加使用指南

在 `assets/js/content.js` 的 `guides` 数组中复制一条现有数据，修改 `id`、`title`、`desc` 和 `body`。首页会自动生成新卡片。
