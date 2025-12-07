# Screen

- devicePixelRatio = 物理像素 / CSS 像素
- window.screen.width / height: 显示器屏幕，不是浏览器窗口。
- window.outerWidth / outerHeight：浏览器整个窗口，包括：标签栏、地址栏、工具栏、滚动条、内容区。
- window.innerWidth / innerHeight：包含浏览器窗口的内容区域 + 滚动条宽度，不包含浏览器的 UI（地址栏、书签栏）。
- document.documentElement.clientWidth / clientHeight：内容区域宽度（不包含滚动条），比 innerWidth 更小。
- document.documentElement.scrollWidth / scrollHeight：文档内容实际尺寸（网页内容总高度/宽度）。

| 名称                     | 说明                       | JS API                                 |
| ------------------------ | -------------------------- | -------------------------------------- |
| 物理分辨率               | 屏幕真实像素               | 无                                     |
| CSS 像素                 | 浏览器渲染像素             | `devicePixelRatio`                     |
| 屏幕尺寸                 | 整个屏幕                   | `screen.width`                         |
| 浏览器窗口               | 含所有浏览器 UI            | `outerWidth`                           |
| 内容区域                 | 页面可显示区域（含滚动条） | `innerWidth`                           |
| 视觉视口                 | 用户看到的区域             | `visualViewport.width`                 |
| 布局视口                 | 网页布局基准               | meta viewport 影响                     |
| 页面可视区域（无滚动条） | 不含滚动条的可视宽         | `document.documentElement.clientWidth` |
| 网页实际内容大小         | 页面总内容尺寸             | `scrollWidth`                          |
