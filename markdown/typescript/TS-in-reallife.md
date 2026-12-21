# 实战中的 TypeScript 技巧

## 从对象集合推导字面量联合类型

路由表的值包含 `fullPath` 字段。可以从这些值的联合类型中提取 `fullPath`，用于菜单项的 `to` 字段：

```typescript
interface FileRoutesByPath {
  '/': { id: '/', fullPath: '/' }
  '/about': { id: '/about', fullPath: '/about' }
}

type Menu<T> = T[keyof T] extends { fullPath: infer Path }
  ? { title: string, to: Path }[]
  : never

const menu: Menu<FileRoutesByPath> = [
  { title: 'Home', to: '/' },
  { title: 'About', to: '/about' },
]
```

这里的 `to` 只能取路由表中 `fullPath` 的值。原示例把类型名写成未定义的 `MenuT`，并将 `to` 写成空字符串；两处都已修正。

## 用判别联合绑定字段

当一个字段决定另一组字段时，可以用判别联合表达互斥关系：

```typescript
type Person = {
  name: string
  age: number
} & (
  | { gender: 'male', strength: number }
  | { gender: 'female', makeup: string }
)

const person: Person = {
  name: 'Alex',
  age: 20,
  gender: 'female',
  makeup: 'natural',
}
```

联合成员里的判别字段必须一致拼写。原示例把 `gender` 拼成 `gener`，所以无法正确依赖该字段收窄类型。

标准 `Omit` 对联合类型会先处理联合类型共有的键。若要分别对联合成员应用 `Omit`，可以使用分布式条件类型：

```typescript
type DistributiveOmit<T, K extends PropertyKey> =
  T extends unknown ? Omit<T, K> : never
```

## 用 `as const` 保留字面量类型

对象变量即使使用 `const` 声明，其可变属性通常仍会被推断为 `string`。`as const` 会让字面量保持精确类型，并把属性标记为只读：

```typescript
const routes = {
  home: '/',
  about: '/about',
} as const

type Route = (typeof routes)[keyof typeof routes]
// '/' | '/about'

function goToRoute(route: Route) {}

goToRoute(routes.home)
goToRoute('/about')
// @ts-expect-error 不是 routes 中的路径
goToRoute('/admin')
```

`as const` 只影响 TypeScript 类型，不会在运行时冻结对象。`Object.freeze()` 会在运行时浅层冻结对象，也会返回浅层只读类型；嵌套对象仍可变：

```typescript
const routes = Object.freeze({
  deep: { name: '/deep' },
})

routes.deep.name = '/hello' // 允许：deep 对象没有被冻结
```
