## 支持服务端渲染(SSR) 设计文档

### 目标

1. 一键开启/关闭 SSR
2. 一键接入，与服务端框架无关
3. 自动在 *views/**.index.tsx* 中导出的组件上添加 `getInitialProps` 方法
4. 本地开发支持预览 SSR
5. 渲染降级；关闭 SSR 模式后，可选择性的降级为预渲染模式

### 实施方案

借助本地启动的 webpack-dev-server 来返回渲染好的 html 文件

1. 需要一份用于服务端渲染的 webpack 配置（serverSideWebpackConfig）

   > 需要一个入口文件，此文件作为 serverSideWebpackConfig 中的入口文件;
   >
   > target 指定为 node;
   >
   > 此份配置的输出模块风格为 commonjs，同时需要指定 library 名称；
   >
   > externals 配置需要指定 package.json 中 dependence 不被构建；
   >
   > Chunk 数量最大为 1，及不允许 split chunks;

2. 创建一个 webpack compiler，获取 compile 后的内容并转换为 commonjs 模块（serverSideBundle）

3. 需要一个模板（serverSideTemplate）

4. 创建应用 -> 渲染（ReactDOMServer.renderToString）-> 生成 html 内容

![](https://cloud.githubusercontent.com/assets/499550/17607895/786a415a-5fee-11e6-9c11-45a2cfdf085c.png)