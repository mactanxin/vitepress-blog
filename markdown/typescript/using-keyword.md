# TypeScript 中的 `using`

TypeScript 5.2 起支持 ECMAScript 显式资源管理提案中的 `using` 和 `await using`。它们会在离开所在作用域时，调用资源的 `[Symbol.dispose]()` 或 `[Symbol.asyncDispose]()`。资源按后进先出的顺序释放。

## 同步释放

对象实现 `[Symbol.dispose]()` 后，可以绑定给 `using`：

```typescript
function getResource() {
  return {
    [Symbol.dispose]() {
      console.log('released')
    },
  }
}

{
  using resource = getResource()
  // 使用 resource
} // 此处调用 resource[Symbol.dispose]()
```

`using` 绑定类似 `const`，不能重新赋值。离开块、函数返回或抛出异常时都会执行释放逻辑。

## 异步释放

异步资源实现 `[Symbol.asyncDispose]()`。`await using` 会等待释放完成，只能出现在 `async` 函数或模块顶层：

```typescript
async function getResource() {
  return {
    async [Symbol.asyncDispose]() {
      await closeConnection()
    },
  }
}

async function run() {
  await using resource = await getResource()
  // 使用 resource
} // 等待 resource[Symbol.asyncDispose]() 完成
```

声明中的 `await` 修饰资源释放，不会自动等待右侧表达式。因此异步工厂需要写成 `await using resource = await getResource()`。

## 文件句柄示例

Node.js 文件句柄本身提供 `close()` 方法。可以用一个小包装器把它接入 `await using`：

```typescript
import { open } from 'node:fs/promises'

async function openDisposableFile(path: string) {
  const filehandle = await open(path, 'r')

  return {
    filehandle,
    async [Symbol.asyncDispose]() {
      await filehandle.close()
    },
  }
}

{
  await using file = await openDisposableFile('thefile.txt')
  // 通过 file.filehandle 读取文件
}
```

## 编译与运行环境

TypeScript 5.2+ 提供语法和类型支持。运行时仍需支持 `Symbol.dispose`、`Symbol.asyncDispose` 及显式资源管理语义；若运行环境不支持，需配置相应 polyfill。使用较低的 `target` 时，TypeScript 可以转换控制流，但不会自动补齐运行时缺少的内建 symbol。

类型检查时，`lib` 需要包含 `esnext.disposable`，例如：

```json
{
  "compilerOptions": {
    "target": "es2022",
    "lib": ["es2022", "esnext.disposable", "dom"]
  }
}
```

有关语义和编译选项，参见 [TypeScript 5.2 发布说明](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-2.html)。
