### Luban 系统的构成

按照功能维度划分，该系统由三个部分组成：

+ CLI

  即 ==@luban-cli/cli==，是一个全局安装的 npm 包，提供了终端里的 `luban` 命令。可以通过 `luban init` 快速创建一个新项目。

+ CLI 服务

  CLI 服务 ==(@luban/cli-plugin-service)== 是一个开发环境依赖。它是一个 npm 包，局部安装在每个

  ==@luban-cli/cli== 创建的项目中。CLI 服务是对 [webpack](http://webpack.js.org/) 和 [webpack-dev-server](https://github.com/webpack/webpack-dev-server) 的上层封装。提供了：

  + 加载其它 CLI 插件的核心服务
  + 一份合理的针对不同环境的 webpack 配置
  + 项目内部的 `luban-cli-service` 命令，提供本地开发、调试和构建服务

+ CLI 插件

  整个系统采用插件式架构开发。一个插件是一个可以向项目中提供可选特性的包，例如 TypeScript、ESLint 以及单元测试等。当使用 `luban init` 命令创建项目时，插件会根据配置写入模板文件、增加配置文件以及扩展 *package.json* 等。在本地开发和构建时，插件同时会去修改 ==webpack== 配置和其他工具的配置。

所以，系统最终在终端中提供了两个命令：`luban` 和 `luban-cli-service`。这两个命令分别在创建项目和运行项时使用，在使用 `luban init` 创建项目阶段称之为 **运行时**，使用 `luban-cli-service serve/build` 命令运行/构建项目阶段称之为 **运行时**：

![Xnip2020-11-04_10-18-08](https://tva1.sinaimg.cn/large/0081Kckwly1gkcxeypsm4j311i0u0n0l.jpg)


无论使用那个命令，都会去调用插件。一个插件必须提供一个 *generator.js* 文件供 ==@luban-cli/cli== 调用，*index.js* 文件则是可选的，供 ==@luban/cli-plugin-service== 调用。

### `luban init <project>`

调用 `luban ini` 命令的详细流程图如下：

![Xnip2020-11-04_10-48-32](https://tva1.sinaimg.cn/large/0081Kckwly1gkcy7m5zaqj30fy0qydh1.jpg)

在最终生成的项目 *package.json* 文件中会出现一个 `__luban_config__` 字段：

![](https://s3.amazonaws.com/media-p.slid.es/uploads/1164820/images/7625143/pasted-from-clipboard.png)

这个字段记录创建项目的名称、选择了哪些特性和注册了哪些插件，在项目内调用 `luban-cli-service serve/build` 命令时会用到。

### `luban-cli-service serve/build`

调用 `luban-cli-service serve/build` 命令的详细流程如下：

![Xnip2020-11-04_11-23-59](https://tva1.sinaimg.cn/large/0081Kckwly1gkcz7zjslrj30ig0kw75n.jpg)

其中绿色块提到的内置插件会被优先调用，这个插件位于 *packages/@luban/cli-plugin-service/src/commands* 和 *packages/@luban/cli-plugin-service/src/config* 目录下，这些内置插件会根据环境的不同提供一份 webpack 配置，同时也会在 `luban-cli-service` 上注册一些可以在项目内调用的命令。
