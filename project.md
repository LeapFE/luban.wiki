# 仓库说明

该仓库包含了 Luban 在运行期间所依赖的插件、库的代码以及开发、构建和发版的脚本代码。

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
│       ├── cli                     # @luban-cli/cli 
│       ├── cli-plugin-babel        # @luban-cli/cli-plugin-babel
│       ├── cli-plugin-commit       # @luban-cli/cli-plugin-commit
│       ├── cli-plugin-eslint       # @luban-cli/cli-plugin-eslint
│       ├── cli-plugin-fetch        # @luban-cli/cli-plugin-fetch
│       ├── cli-plugin-router       # @luban-cli/cli-plugin-router 
│       ├── cli-plugin-service      # @luban-cli/cli-plugin-service
│       ├── cli-plugin-store        # @luban-cli/cli-plugin-store
│       ├── cli-plugin-stylelint    # @luban-cli/cli-plugin-stylelint
│       ├── cli-plugin-typescript   # @luban-cli/cli-plugin-typescript
│       ├── cli-plugin-unit-test    # @luban-cli/cli-plugin-unit-test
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
