# 语文书漏洞 · 总站

初中语文（统编版 2024 审定）六册课文分站的总目录站。

已收录：七上 24 课、七下 25 课、八上 26 课、八下 24 课、九上 27 课、九下 23 课，共 149 课、36 个单元。

## 目录结构

```
index.html              总站（单文件，含全部数据与交互）
sites/
  _template/index.html  分站模板，复制改名即可用
  7a-01/index.html      示例：七上第 1 课《春》
.nojekyll               关闭 GitHub Pages 的 Jekyll 处理
```

## 新增一课分站

1. 复制 `sites/_template/` 为 `sites/<课文id>/`，例如 `sites/8b-14/`。
2. 改写其中的课文内容。
3. 打开 `index.html`，在 `published: []` 里加入课文 id：

```js
published: ["7a-01", "8b-14"],
```

自定义路径：

```js
sites: { "9a-05": "./sites/nine-a-05/index.html" },
```

## 课文 id 规则

`册次-课次两位`，册次为 `7a` `7b` `8a` `8b` `9a` `9b`，课次补零。
例：八下第 3 课 → `8b-03`；九上第 12 课 → `9a-12`。

教材如有修订，以正式出版本为准。
