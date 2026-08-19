<div align="center">

# 🌿 洛克王国主题个人主页 ✨

*ROCO Academic Homepage Template*

### 把学术旅程，装进一座会发光的小屋

一款带着「洛克王国」气息的 Jekyll 学术主页模板。

在这里，论文是一路收集的徽章，项目是刚刚解锁的新地图，  
博客是冒险手记，而每一条学术动态，都是旅途中闪闪发亮的小事件。⭐

不用和复杂的前端魔法缠斗——  
填好资料、换上头像、推送到 GitHub Pages，  
你的专属学术小屋就可以正式开门营业啦！🏡

[🌐 在线示例](https://sxswz213.github.io/)

<br>

[![ROCO Academic Homepage Template 示例](example.png)](https://sxswz213.github.io/)

<sub>🌱 愿每一份认真做出的研究，都能拥有一个可爱又体面的展示角落。</sub>

</div>

## 模板来源

本项目基于原 `Academic Homepage Template` 改造而来，保留 MIT License，并感谢原模板提供的 Jekyll 页面结构、数据组织方式和学术主页基础样式。

## 功能

- 使用 Jekyll 生成静态网站，适合部署到 GitHub Pages。
- 通过 `_config.yml` 管理站点标题、导航栏、联系方式和页脚。
- 通过 `_data/*.yml` 管理新闻、成员、奖项、服务活动等内容。
- 通过 `assets/ref.bib` 和 `jekyll-scholar` 管理论文列表。
- 固定「喵喵」绿色主题，背景图为 `images/miaomiao.png`（可在 `_sass/SHB_css.scss` 中修改配色和背景图）。
- 头像 / 横幅 / 论文配图均为可选：字段留空或注释掉时不会渲染任何占位框，填好真实图片路径后才会显示。

## 使用方式

安装依赖：

```bash
bundle install
```

本地预览：

```bash
bundle exec jekyll serve
```

浏览器打开：

```text
http://127.0.0.1:4000/
```

只构建静态文件：

```bash
bundle exec jekyll build
```

## 快速定制

1. 修改 `_config.yml`：站点标题、邮箱、机构、URL、导航栏和页脚信息。
2. 修改 `_data/pi.yml`：个人简介、教育经历、主页链接、Google Scholar、ResearchGate 和 CV 路径。
   - 想显示头像：把照片放进 `images/`，再把 `# photo: xxx.jpg` 这一行取消注释并改成你的文件名；不填就不会显示头像框。
3. 想显示主页横幅：把图片放进 `images/`，再把 `_pages/home.md` 前置元数据里的 `# banner_image: /images/xxx.jpg` 取消注释并填好路径；不填就不会显示横幅。
4. 替换 `images/miaomiao.png`：页面背景图；配色可在 `_sass/SHB_css.scss` 的 `body` 选择器中调整。
5. 修改 `assets/ref.bib`：添加论文 BibTeX；每条论文可选填 `image` 字段（对应 `images/papers/` 下的文件名）来显示配图，不填则不显示图片框。
6. 修改 `_data/`、`_pages/`、`_posts/`：更新新闻、页面和博客内容。

## 许可证

本项目遵循 MIT License。详见 `LICENSE`。
