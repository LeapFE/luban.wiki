# 仓库说明

该仓库包含了 Luban 在运行期间所依赖的插件、库的代码以及开发、构建和发版的脚本代码。

Luban 使用了 [lerna](https://lerna.js.org/) 来管理代码和发布包到 [npm](https://www.npmjs.com/)。使用了 [vercel](https://vercel.com/) 一键发布/预发布文档。

## 目录结构

仓库代码目录结构如下：
```shell
├── doc                        # 文档所在目录
│   ├── .vuepress                # 存放全局文档配置、组件和静态资源等
│   │   ├── config.js              # 文档配置的入口文件
│   │   └── styles                 # 文档样式配置相关的文件
│   ├── README.md                # 文档首页 Markdown 文件
│   ├── config                   # 所有 "配置" 栏目下的 Markdown 文件
│   └── document                 # 所有 "文档" 栏目下的 Markdown 文件
├── packages                   # 包所在目录
│   ├── .eslintrc                 # 对 @luban 目录下的文件生效的 eslint 配置
│   └── @luban
│       ├── cli                     # @luban-cli/cli 在终端提供全局的 `@luban-cli/cli init` 命令
│       ├── cli-plugin-babel        # @luban-cli/cli-plugin-babel 提供 babel 相关支持
│       ├── cli-plugin-commit       # @luban-cli/cli-plugin-commit 提供代码提交相关支持
│       ├── cli-plugin-eslint       # @luban-cli/cli-plugin-eslint 提供 eslint 相关支持
│       ├── cli-plugin-fetch        # @luban-cli/cli-plugin-fetch 提供数据获取相关支持
│       ├── cli-plugin-router       # @luban-cli/cli-plugin-router 提供路由相关支持
│       ├── cli-plugin-service      # @luban-cli/cli-plugin-service 提供本地开发/构建功能
│       ├── cli-plugin-store        # @luban-cli/cli-plugin-store 提供全局状态管理支持
│       ├── cli-plugin-stylelint    # @luban-cli/cli-plugin-stylelint 提供 stylelint 支持
│       ├── cli-plugin-typescript   # @luban-cli/cli-plugin-typescript 提供 ts 支持
│       ├── cli-plugin-unit-test    # @luban-cli/cli-plugin-unit-test 提供 单元测试 支持
│       ├── cli-shared-types        # @luban-cli/cli-shared-types
│       └── cli-shared-utils        # @luban-cli/cli-plugin-utils
├── scripts
│   ├── .eslintrc              # 对 scripts 目录下的文件生效的 eslint 配置  
│   ├── build.js               # 构建脚本
│   ├── constant.js            # 一些常量
│   ├── publish.js             # 发布脚本
│   ├── test.js                # 测试脚本
│   └── utils.js               # 一些工具函数
```

其中 *packages/@luban*  下的插件包目录结构如下：

```shell
├── .npmignore         # 指定哪些文件或目录在发布时被忽略
├── CHANGELOG.md       # 更新记录
├── LICENSE            # 许可证
├── README.md          # 包说明
├── dist               # 包构建时产出目录
├── package.json
├── src                # 包源代码目录
│   ├── generator.ts   # 该文件会被 @luban-cli/cli 在创建项目时调用
│   ├── index.ts       # 该文件会被 @luban-cli/cli-plugin-service 在运行项目时调用
│   └── template       # (可选)创建项目时写入的模板文件
├── tsconfig.json      # typescript 配置，继承自仓库根目录下的 tsconfig.json
├── types.d.ts         # 声明一些没有类型声明的模块

```

**特别说明**

*cli-shared-types* 只是导出一些全局定义的接口和类型，另外 *cli* 和 *cli-plugin-service* 编译出来的类型声明文件也会拷贝到该包的 *dist* 目录下。

*cli-shared-utils* 提供了一些工具函数，比如日志打印、模块加载、规则检验等。

