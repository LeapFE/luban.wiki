## 支持 MPA 设计文档

### 目标

为开发者提供快速构建多页应用的服务：

1. 一键开启构建多页应用
2. 可配置
3. 本地预览

### 实施方案

在 *luban.config.ts* / *luban.config.js* 配置文件中新增一个 `ssr` 的配置项：

```typescript
type MPA = boolean | {
  [entry: string]: {
    path: string | string[];
    filename?: string;
    template?: string;
    open?: boolean;
  }
};

// 例如
const mpa: MPA = {
  "app": {
    path: "src/app.tsx",
    filename: "app.html",
    tempalte: "template/app.html",
    open: true,
  },
  "main": {
    path: "src/main.tsx",
    filename: "main.html",
    tempalte: "template/main.html",
    open: false,
  },
};
```

该配置项的值为一个 Boolean 或者 Object。

1. 当值为 Boolean 时：

   > 默认 *src/views* 下面的所有目录中的 *index.tsx*作为入口文件；
   >
   > `path` 为 `src/views/**/index.tsx`
   >
   > `filename` 以目录名称命名，即 `${dir}.html`；
   >
   > `template` 默认为 *template/index.html*；
   >
   > `open` 默认为 `true`。
   >
   > 此时，其他地方制定的 `entry` 参数均失效。 

2. 当值为 Object 时：

   > 每一项作为一个入口。
   >
   > `path` 可以指定入口得路径(相对或者绝对路径)；
   >
   > `filename` 指定输出的HTML文件名，缺省时以入口名称作为默认值；
   >
   > `template` 指定入口对应的HTML模板路径(相对或者绝对路径)，缺省时以 `template/index.html` 作为模板；
   >
   > `open` 指定是本地开发时否打开这个入口，默认 `true`。

