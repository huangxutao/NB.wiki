## 最初想法

一开始有尝试 HTML5 的 [contenteditable](https://developer.mozilla.org/zh-CN/docs/Web/Guide/HTML/Content_Editable) 的属性结合 JavaScript 做一个语法高亮的 Markdown 编辑器

现实有点骨感，然后就没有然后了
## 开源社区

### 核心功能：

拥抱 [codemirror](https://codemirror.net/)，根具其提供的 api 便可毫无压力的搭建一个 Markdown 编辑

[后期总结拎出](https://github.com/huangxutao/WidgetJs/blob/master/w-2/editor.js)

### UI

当然光有这些还是不够的，在 UI 方面就借鉴了一款在线 Markdown 编辑器 [马克飞象](https://maxiang.io/)

还有语法高亮的配色参考了,神级编辑器 [Atom](https://atom.io/) 的高亮配色

### 辅助

最后解析 markdown 为 html,采用开源库 markded，就不多说了，[这里](https://github.com/chjj/marked)讲的很清楚了

## 效果鉴赏

![](https://oblky3j33.qnssl.com/images/markdown-editor-2.png)

![](https://oblky3j33.qnssl.com/images/markdown-editor-1.png)

![](https://oblky3j33.qnssl.com/images/markdown-editor-3.png)

![](https://oblky3j33.qnssl.com/images/markdown-editor-4.png)

![](https://oblky3j33.qnssl.com/images/markdown-editor-5.png)
