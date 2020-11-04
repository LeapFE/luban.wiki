## 支持 react-component-library(lib) 设计文档

### 目标

为开发者提供快速创建基于 React 的第三方库的服务，包括但不限于构建、发布、测试等。

1. 只支持 TypeScript
2. 支持三种 ESLint Config(eslint-config-leap, eslint-config-airbnb, eslint-config-standard)
3. 只支持 Less，但是提供产出 CSS 和 Less 文件的服务
4. 提供可选的 StyleLint Config
5. 提供可选的 Commitizen + Commitlint + Changelog
6. 支持构建 ESModule、CommonJS 和 UMD 模块系统
7. 图片、字体等媒体资源处理方案
8. 提供一个内置的本地开发服务，方便预览和验证
9. 单元测试和测试覆盖率方案
10. 发布和预发布方案

### 实施方案

在现有创建项目的流程上创建一个分支：

![image-20201104235216237](https://i.loli.net/2020/11/04/t6GJN3nC5EuLKg4.png)

黑色块为现有的创建项目的流程，白色块为新增的创建 Lib 的流程。

新增一个package: @luban-cli/cli-lib-service，将提供以下服务：

1. 提供命令 `cli-lib-service publish`，发布版本

   > 对 [np](https://github.com/sindresorhus/np) 的上层封装

2. 提供命令 `cli-lib-service build`，进行构建

   > 使用 [Gulp ](https://github.com/gulpjs/gulp) 执行构建任务，构建产出 ESModule、CommonJs 和 UMD 模块的代码

3. 提供命令 `cli-lib-service serve`，开启本地服务预览和验证

   > 对 webpack 和 webpack-dev-server 轻量上层封装

4. 提供一份用于启动本地服务和构建 [UMD(Universal Module Definition)](https://github.com/umdjs/umd) 模块系统的 webpack 配置

   > 根据 preset 生成一份合理的 webpack 配置文件到项目里
   
5. 提供命令 `cli-lib-service test`，运行单元测试；`cli-lib-service coverage` 收集测试覆盖率

   > [jest](https://jestjs.io/) + [enzyme](https://enzymejs.github.io/enzyme/) 来测试组件和 react hooks 以及收集测试覆盖率

所以 @luban-cli/cli-lib-service 时默认安装在项目内的(默认项目的开发依赖)。