# 三国演义全人物星图

一个可直接部署到 GitHub Pages 的纯静态网页原型。页面使用单文件 `index.html` 实现深色宇宙风格的人物关系星图，内置三国演义主要人物与关系数据，不依赖后端、数据库或构建工具。

## 功能

- Canvas 星图关系网络
- 深色星云背景、发光节点、半透明关系线
- 节点根据关系数量与层级自动调整大小
- 默认聚焦曹操，并突出曹操、刘备、孙权、诸葛亮、关羽等核心人物
- 鼠标拖拽移动视图，滚轮缩放
- 可切换移动视图 / 旋转视图
- 支持开始 / 停止自动旋转
- 支持星云布局 / 分层布局切换
- 支持按阵营、身份、层级筛选
- 支持搜索姓名、别名、官职、阵营、身份
- 点击节点查看右侧详情：名称、官职、分类、主要事件、简介、主要关系
- 底部展示关系最多 / 最重要节点，点击可聚焦
- 适配桌面与手机

## 本地打开

最简单的方式：

```bash
open index.html
```

也可以直接在文件管理器中双击 `index.html`。

如果希望用本地静态服务器预览：

```bash
python3 -m http.server 8080
```

然后访问：

```text
http://localhost:8080/
```

## 部署到 GitHub Pages

1. 将本项目推送到 GitHub 仓库。
2. 进入仓库的 `Settings`。
3. 打开 `Pages`。
4. 在 `Build and deployment` 中选择 `Deploy from a branch`。
5. Branch 选择 `main`，目录选择 `/root`。
6. 保存后等待 GitHub Pages 部署完成。

项目包含 `.nojekyll`，GitHub Pages 会按纯静态文件发布，不经过 Jekyll 处理。

## 数据结构

人物数据在 `index.html` 的 `graphData.nodes` 中，关系数据在 `graphData.edges` 中。

每个人物节点包含：

- `id`
- `name`
- `alias`
- `category`
- `level`
- `role`
- `office`
- `events`
- `bio`

每条关系包含：

- `source`
- `target`
- `relation`
- `event`

后续扩展时只需要继续补充这两组数据即可。
