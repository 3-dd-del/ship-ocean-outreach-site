# 船海知识传播实践

本项目以船舶与海洋知识传播为主题，记录从选题、知识组织到网站和短片制作的实践过程。网页包含项目介绍、助力网站、作品展示和制作过程对比。

## 在线观看

| 内容 | 入口 |
| --- | --- |
| 船海知识传播实践 | [打开网站](https://3-dd-del.github.io/ship-ocean-outreach-site/) |
| 船海故事短片（约 3 分钟） | [打开站内播放器](https://3-dd-del.github.io/ship-ocean-outreach-site/#s06-works) |
| 《星槎渡》完整版（约 11 分钟） | [在线播放](https://3-dd-del.github.io/ship-ocean-outreach-site/assets/xing-chadu.mp4) · [下载 MP4](https://github.com/3-dd-del/ship-ocean-outreach-site/releases/download/media-v1/xing-chadu.mp4) |
| 助力网站《千年舟谱》 | [打开网站](https://3-dd-del.github.io/qiannian-zhoupu/) |

## 在本地运行

项目使用原生 HTML、CSS 和 JavaScript。克隆后可以直接打开 `index.html`。如需播放视频，先将 [视频发布页](https://github.com/3-dd-del/ship-ocean-outreach-site/releases/tag/media-v1) 上的 `s06-story.mp4` 和 `xing-chadu.mp4` 下载到 `assets/`，然后刷新页面。已安装 GitHub CLI 时，也可以在仓库根目录运行以下命令。

```sh
gh release download media-v1 --repo 3-dd-del/ship-ocean-outreach-site --pattern '*.mp4' --dir assets --clobber
```

站点由 GitHub Actions 部署到 GitHub Pages。部署从 GitHub Release 下载网页播放版并检查 SHA-256，视频文件作为站点资源随页面发布。

## 许可证、版权与免责声明

- **代码**：仓库中的 HTML、CSS、JavaScript 和部署脚本采用 [MIT License](LICENSE)。
- **内容与素材**：视频、音频、图片、文字作品及第三方素材的权利由相应权利人保留。页面背景音乐为 Rumer 的《Aretha》。对外展示和提供观看入口不构成对素材的再授权。复制、改编或再发布素材前，请取得适用许可。涉及权属或署名问题，可通过本仓库的 [Issues](https://github.com/3-dd-del/ship-ocean-outreach-site/issues/new) 联系项目维护者。
- **免责声明**：网站及作品用于学习、交流与项目展示，内容按现状提供。船舶和海洋相关内容仅供参考。外部链接的内容由相应站点负责。代码的免责条款见 [MIT License](LICENSE)。
