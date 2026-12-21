# Advanced TypeScript Exercises

## 用 `infer` 提取包装类型

条件类型可以用 `infer` 在匹配过程中声明待推断的类型变量。下面的类型提取 `Promise` 的兑现值类型：

```typescript
type UnwrapPromise<T> = T extends Promise<infer Value> ? Value : never

type StringResult = UnwrapPromise<Promise<string>> // string
type ObjectResult = UnwrapPromise<Promise<{ field: number }>>
// { field: number }
```

`Promise` 可以嵌套，也可以和普通类型组成联合类型。若目标是模拟 `await` 的递归解包行为，应使用内置 `Awaited<T>`（TypeScript 4.5 起提供），而不是上面的单层类型。

```typescript
type Nested = Awaited<Promise<Promise<number>>> // number
type Mixed = Awaited<boolean | Promise<number>> // boolean | number
```

## 其他 `infer` 用法

从数组类型中提取元素类型：

```typescript
type ElementOf<T> = T extends readonly (infer Element)[] ? Element : never

type StringElement = ElementOf<readonly string[]> // string
```

从对象属性中提取类型：

```typescript
type Surprise<T> = { inside: T }
type UnpackSurprise<T> = T extends Surprise<infer Value> ? Value : never

type NumberValue = UnpackSurprise<Surprise<number>> // number
```

也可以根据属性名提取属性类型：

```typescript
type PropertyOf<T, K extends keyof T> = T[K]

type User = { id: number, name: string }
type UserId = PropertyOf<User, 'id'> // number
```

若要把已知对象形状转换为元组，可以在条件类型中推断每个属性：

```typescript
type ABC<A, B, C> = { a: A, b: B, c: C }
type ABCIntoTuple<T> = T extends ABC<infer A, infer B, infer C>
  ? [A, B, C]
  : never

type ExampleTuple = ABCIntoTuple<ABC<string, boolean, number>>
// [string, boolean, number]
```

## 泛型约束不等于类型相同

`T extends User` 只表示 `T` 至少满足 `User` 的结构。调用方可以传入带有更多属性或更窄字段类型的子类型，所以函数不能随意返回一个普通 `User` 并声称它仍是原来的 `T`。

```typescript
type User = {
  id: number
  kind: string
}

function makeCustomer<T extends User>(user: T): T {
  return {
    id: user.id,
    kind: 'customer',
  }
  // 错误：T 可能包含额外属性，也可能把 kind 限定为其他字符串
}
```

例如，下面的 `SpecialUser` 有 `admin` 属性，且 `kind` 只能是 `'user'`。返回 `{ id, kind: 'customer' }` 不满足这个具体类型。

```typescript
type SpecialUser = User & { admin: true, kind: 'user' }
```

如果函数会改写 `kind`，返回类型就应明确表达这个变化。此示例假设输入是可枚举的普通数据对象；对象展开是浅拷贝。

```typescript
function makeCustomer<T extends User>(
  user: T,
): Omit<T, 'kind'> & { kind: 'customer' } {
  return { ...user, kind: 'customer' } as Omit<T, 'kind'> & {
    kind: 'customer'
  }
}
```

## 让两个参数保持同一类型

两个参数分别声明为 `string | number` 时，TypeScript 会允许它们各自独立取联合类型中的任一成员。用一个泛型参数也不能保证两者相同，因为编译器可以把 `T` 推断为整个联合类型。

重载可以限制调用点只接受两种配对：

```typescript
function formatPair(a: string, b: string): string
function formatPair(a: number, b: number): number
function formatPair(a: string | number, b: string | number) {
  if (typeof a === 'string' && typeof b === 'string') {
    return `${a}:${b}`
  }

  if (typeof a === 'number' && typeof b === 'number') {
    return a + b
  }

  throw new TypeError('Arguments must have the same type')
}

formatPair(2, 3) // 合法
formatPair('a', 'b') // 合法
// @ts-expect-error 参数类型必须匹配
formatPair(1, 'a')
```
