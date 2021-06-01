## ✨ 特性

### 支持的功能

- `babel` ：转译任务使用的转译器
- `cjs` ：转译为 CommonJS 模块
- `dts` ：生成 TypeScript 类型声明文件
- `esm` ：转译为 ECMAScript 模块
- `tsc` ：TypeScript 转译任务与 `dts` 任务使用的转译器
- `umd` ：打包为 UMD 模块
- `workspace` ：工作空间

### 默认启用的功能

#### `babel`

- 默认启用如下插件：

  - _@babel/plugin-proposal-async-do-expressions_
  - _@babel/plugin-proposal-class-static-block_
  - _@babel/plugin-proposal-decorators_
  - _@babel/plugin-proposal-do-expressions_
  - _@babel/plugin-proposal-export-default-from_
  - _@babel/plugin-proposal-private-property-in-object_
  - _@babel/plugin-proposal-throw-expressions_
  - _@babel/plugin-syntax-dynamic-import_

- 默认启用如下预设：

  - `@babel/preset-env`
  - `@babel/preset-react`

    - 如果 _package.json_ 的 `dependencies` 或是 `peerDependencies` 中包含 _react_ ，则以 _react_ 作为 _jsx_ 导入源，否则以 _wc-jsx_ 作为 _jsx_ 导入源
    - 如果 `!new SemverRange('<17').intersects(new SemverRange(react))` （也就是当前项目不需要兼容 react 17 以下的版本），则配置 `runtime` 为 `'automatic'` ，否则配置  `runtime` 为 `'classic'`

- 如果 _package.json_ 的 `dependencies` 或是 `peerDependencies` 中包含 `/^@babel\/runtime(-corejs(?<corejs>\d))?$/` ，则启用 _@babel/plugin-transform-runtime_

#### `cjs`

- 当满足如下条件之一时，启用 `cjs` 任务：

  - _package.json_ 的 `type` 字段为 `'commonjs'`
  - _package.json_ 配置了 `main` 字段，并且 `!/\.umd\./i.test(main) && !main.endsWith('.mjs')`

- 如果 _package.json_ 配置了 `main` 字段，则：

  - 以 `dirname(main)` 作为产物目录
  - 以 `extname(main)` 为转译任务输出文件的扩展名

#### `dts`

- 当 _package.json_ 配置了 `types` 或是 `typings` 字段，并且满足如下所有条件时，启用 `dts` 任务：

  - `types` / `typings` 的值是字符串
  - `types` / `typings` 的值以 `'.d.ts'` 结尾
  - 如果 _package.json_ 配置了 `main` 或是 `module` 字段，`dirname(types)` / `dirname(typings)` 与 `dirname(main)` 或是 `dirname(module)` 不重叠

    > 例如以下 _package.json_ 配置将不会启用 `dts` 任务：
    >
    > ```json
    > { "main": "lib/index.js", "types": "lib/index.d.ts" }
    > ```

#### `esm`

- 当满足如下条件之一时，启用 `esm` 任务：

  - _package.json_ 的 `type` 字段为 `'module'`
  - _package.json_ 配置了 `main` 字段，并且 `!/\.umd\./i.test(main) && main.endsWith('.mjs')`
  - _package.json_ 配置了 `module` 字段

- 如果 _package.json_ 配置了 `module` 字段，则：

  - 以 `dirname(module)` 作为产物目录
  - 以 `extname(module)` 为转译任务输出文件的扩展名

  否则，如果 _package.json_ 配置了 `main` 字段，并且 `main.endsWith('.mjs')`：

  - 以 `dirname(main)` 作为产物目录
  - 以 `'.mjs'` 为转译任务输出文件的扩展名

#### `umd`

- 当 _package.json_ 配置了 `main` 字段，并且 `/\.umd\./i.test(main)` 时，启用 `umd` 任务
- 默认以 `'./src/index.{tsx,ts,jsx,mjs,js,es}'` 为入口文件
- `umd` 会按以下步骤提取默认的全局名称 _global name_ ：

  - 如果 _package.json_ 配置了 `main` 字段，则以 `basename(main).split('.')` 的第一个非空字符串作为全局名称
  - 如果上一步提取结果为空，并且 _package.json_ 配置了 `name` 字段，则以 `pkg.name.split('/').reverse()[0]` 作为全局名称
  - 如果上一步提取结果为空，则以 `basename(process.cwd())` 作为全局名称

  上述步骤提取的全局名称 `name` ，如果满足 `/[^a-z_]/i.test(name)` ，则令 `name` 为 `PascalCase(name)` ，否则令 `name` 为 `name.toUpperCase()`

#### `workspace`

- 默认从以下配置中提取工作空间内的子项目：

  - _lerna.json_ 的 `packages` 字段
  - _package.json_ 的 `workspaces.packages` 字段

- 支持工作空间的嵌套
- 支持工作空间的根项目启用转译打包任务

## ⚙️ 配置
