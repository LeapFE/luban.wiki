> 开始请确保 [node](https://nodejs.org/en/download/) 版本 >= 10+，且安装了 [yarn](https://yarn.bootcss.com/)。

## 安装依赖

将仓库代码下载到本地之后，进入仓库目录，执行：

```shell
yarn run bootstrap
```

然后执行：

```shell
yarn run build
```

编译所有包，完成后每个包下面会出现一个 *dist* 目录。

## 本地创建一个项目

进入 *@luban-cli/cli* 的 *bin* 目录：

```shell
cd packages/@luban/cli/bin
```

执行：

```shell
node index.js init project_name -l 
```

将会在 *luban/packages/@luban/cli/bin*目录下创建一个名叫 *project_name* 的项目，注意加上 `-l` 参数，这将会安装和调用本地的插件。后面的本地调式和验证也会使用这种方式。

> 注意上面的项目名一定要是 *project_name*，因为这个目录是被 git 忽略的。如果要使用别的项目名称，记得在 *.gitignore* 中忽略该项目名称。

## 本地调试和验证

进入  *@luban-cli/cli* 的 *bin* 目录后，执行：

```shell
node --inspect-brk index.js init project_name -l
```

然后在 chrome 浏览器地址栏输入：**chrome://inspect**，可以看到：

![image-20201104114002052](https://tva1.sinaimg.cn/large/0081Kckwly1gkcznzbj5qj31he0u00y3.jpg)

点击 **inspect**，可以看到断点暂停在了 *bin/index.js* 文件的第一行：

![image-20201104114036080](https://tva1.sinaimg.cn/large/0081Kckwly1gkczokfcu8j31gl0u0tqx.jpg)

可以在代码指定的关键阶段添加 `debugger` 关键字，告诉 Chrome DevTools 在何处暂停程序执行。更多关于调试的技巧可以阅读  [Node.js 调试指南](https://github.com/nswbmw/node-in-debugging)。

## 工程所有可用脚本

```json
# lint 所有 packages 的代码
"eslint:packages": "eslint -c packages/.eslintrc packages/**/*.ts",
# 以严格模式 lint 所有 packages 的代码
"eslint:packages:strict": "eslint --report-unused-disable-directives --no-inline-config -c packages/.eslintrc packages/**/*.ts",
# lint scripts 目录下的 JavaScript 代码
"eslint:scripts": "eslint -c scripts/.eslintrc scripts/*.js",
# 美化 package 的代码
"format:packages": "prettier --write 'packages/**/*.ts'",
# 检查 package 的代码是否美化了
"format:check:packages": "prettier --check 'packages/**/*.ts'",
# 美化 scripts 目录下的 JavaScript 代码
"format:scripts": "prettier --write 'scripts/*.js'",
# 检查产生了代码变更的 package 是否有类型错误
"check:type:changed": "node scripts/build.js --check --onlyChanged",
# 检查所有的包是否有类型错误
"check:type": "node scripts/build.js --check",
# 构建产生了代码变动的 package
"build:changed": "node scripts/build.js --onlyChanged",
# 构建所有的 package
"build": "node scripts/build.js",
# 对所有包发布 beta 版本
"publish:beta": "node scripts/publish.js --tag=beta",
# 对所有包发布 latest 版本
"publish:latest": "node scripts/publish.js --tag=latest",
# 对产生了代码变更的包运行单元测试
"test:changed": "node scripts/test.js --onlyChanged",
# 对所有包运行单元测试
"test": "node scripts/test.js",
# 收集测试覆盖率
"jest-coverage": "yarn jest --coverage --color -i .*@luban/.*/.*\\.test\\.ts$",
# 用于提交代码
"commit": "lint-staged && git-cz",
# 链接本地的 package 并且安装依赖
"bootstrap": "lerna bootstrap",
# 清空所有 package 下的 node_modules
"clean": "lerna clean",
# 清空所有 package 下的 dist
"clear": "rimraf packages/**/dist/",
# 启动本地服务以文档预览
"doc:dev": "vuepress dev doc --open --temp .temp",
# 构建文档
"doc:build": "vuepress build doc --temp .temp",
# 发布文档
"doc:pub": "vercel --prod",
# 预发布文档
"doc:pub:dev": "vercel"
```
