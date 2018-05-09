- what: webpack 是什么？
- why: 使用 webpack 带来了的好处？
- how: 怎么使用 webpack ?

***

## 几个核心概念

- context: 定义上下文，基础目录，需要打包的文件的绝对路径，将从中解析出入口文件及 loader 执行的目标
- entry: 定义 webpack 打包的入口文件
  - app: 主入口文件，可以配置为一个数组，即多个入口文件
  - vendor: 提取该配置下的依赖为独立打包入口?
- output: 定义存放打包之后的文件的路径
- plugins: 允许打包过程中动态插入一些参数等，如 title, favico
- resolve: 定义模块如何被解析
  - modules：定义被解析的模块
  - extensions: 扩展
  - alias: 创建 require 或 import 的别名，让编码过程中的模块引用更简单
- loader: webpack 只能识别 javascript, 除此之外的文件需要用不同的 loader 进行处理，比如图片使用 url-loader 或 file-loader, css 需要用 css-loader, 在 module 中进行定义。 

## 工作流程

1. 对代码进行抽离,切割。其中，loader 发生在
2. 异步加载 chunk.

## 常用插件

### [HtmlWebpackPlugin](https://webpack.js.org/plugins/html-webpack-plugin/)

   生成 index.html, 该 html 文件包含了打包之后生成的 chunk 文件，可直接指定一个已自定义好的 index.html。

   常用配置项：
  
  - template：指向自定义的 .html，如 SPA 下用于渲染组件，包含有 app 根节点的 index.html 文件.
  - minify: 对 .html 的额外处理，压缩，去空格等。
  - favicon: 网页 favicon,
  - title: 网页 title,
  - [more options](https://github.com/jantimon/html-webpack-plugin#options)
  
 用 chunk 生成 .html 文件时的思考：

  > 用HtmlwebpackPlugin生成html页面时，要注意chunks的顺序，默认情况下是按照chunks的字典顺序的反序排列（入口命名的字典顺序产生了chunks数组元素的id值，默认排序为auto，反向排列id值）的，如果要改变，比如安装chunks的数组下标顺序，那么可以设置chunksSortMode : "none",或者设置一个排序函数。问题是，chunks的元素id一开始用排序方法与后来（设置或不设置）排序方法规则上有差异，造成了指定auto或者none都不能达到目的。最后，只能对入口做规范，比如让公用的打包为z开头的字母（保证为最后的chunk），再采用auto排序，可以做到公用chunk被首先加载

## 常用功能举例分析

### 热替换

   开发环境下的热替换，see [Hot Module Replacement](https://webpack.js.org/concepts/hot-module-replacement/)

### 异步加载

 通过一个 installedChunks 哈希表标识拆分后的 chunk 是否已经被加载, 未被加载则动态生成 script 标签进行加载

```js
      var head = document.getElementsByTagName('head')[0];
      var script = document.createElement('script');
      script.type = 'text/javascript';
      script.charset = 'utf-8';
      script.async = true;
      script.src = __webpack_require__.p + "" + chunkId + "." + ({"0":"pageA","1":"pageB","3":"vendor"}[chunkId]||chunkId) + "." + {"0":"e72ce7d4","1":"69f6bbe3","2":"9adbbaa0","3":"53fa02a7"}[chunkId] + ".js";
      head.appendChild(script);
```
  
### 静态资源缓存问题

  场景：托管在阿里云上的静态图片资源，替换图片时，图片内容变了但图片名字没变，替换完成进行预览，看到的图片还是原来的图片。
  原因: 浏览器缓存机制导致。浏览器通过资源名判断资源是否已经请求过，因为图片资源名字没有变化，所以就算替换了图片，浏览器用的资源还是缓存的资源，并不会请求新的图片。
  解决办法： 
  利弊：

### 根据配置重命名图片
### ...  

细节待完善...

## 参考

- https://webpack.js.org/concepts/
- https://github.com/happylindz/blog/issues/6
- https://medium.com/@rajaraodv/webpack-the-confusing-parts-58712f8fcad9