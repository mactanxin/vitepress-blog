# TypeScript 每日练习

## 实现 `DeepPartial`

`Partial<T>` 只把第一层属性设为可选。下面的 `DeepPartial<T>` 会递归处理普通对象、数组和元组；函数类型保持原样。此实现面向数据类型，不处理 `Date`、`Map` 等内建对象。

```typescript
type DeepPartial<T> =
  T extends (...args: any[]) => unknown
    ? T
    : T extends readonly unknown[]
      ? number extends T['length']
        ? T extends unknown[]
          ? DeepPartial<T[number]>[]
          : readonly DeepPartial<T[number]>[]
        : { [Index in keyof T]?: DeepPartial<T[Index]> }
      : T extends object
        ? { [Key in keyof T]?: DeepPartial<T[Key]> }
        : T
```

```typescript
type Settings = {
  profile: { name: string }
  tags: string[]
  pair: [string, { enabled: boolean }]
}

type PartialSettings = DeepPartial<Settings>
// profile.name 可省略；tags 保留 string 元素；pair 的元素可省略并递归处理
```
