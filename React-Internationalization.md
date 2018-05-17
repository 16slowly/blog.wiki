# 背景
  威爱通需要支持国际化，由于需要支持的语种类型简单，且应用本身

# 实现过程
 
- 静态资源，webpack 打包时生成不同语种的 bundle.js 文件
- 动态资源
  - 通过 HTTP Request header 的 Accept-Languge 字段告知服务器所请求的资源语言类型。 
  - 通过 cookie 告知。

# 参考
- https://www.smashingmagazine.com/2017/01/internationalizing-react-apps/