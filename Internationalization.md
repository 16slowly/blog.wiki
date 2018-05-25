# 背景
  威爱通需要支持国际化，由于需要支持的语种类型简单，且应用本身

# 国际化的目的及难点

- 不同语种之间产生 UI 样式上的差异，比如同一句话，英语长度可能比中文长。
- 不同地区的语言表达习惯。
- 信息展示习惯有地域性。
- ... 

# 几种方案
- Internationalization React App

# 实现思路

- webpack [I18nWebpackPlugin](https://webpack.docschina.org/plugins/i18n-webpack-plugin/)
- [react-intl](https://github.com/yahoo/react-intl/wiki#intro-guides)
  - babel-plugin-react-intl: 提取组件中的所有文本，方便进行 translate
  - intilProvider
- 针对不同语言分别建站，适用于大型应用

## 资源类型

- 静态资源，webpack 打包时生成不同语种的 bundle.js 文件
- 动态资源，告知服务器所请求的资源语言类型，由服务器直接提供满足展示要求的语言类型
  - 通过 HTTP Request header 的 Accept-Languge 字段告知服务器所请求的资源语言类型。 
  - 通过 cookie 告知。

# 参考

- https://www.smashingmagazine.com/2017/01/internationalizing-react-apps/
- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl