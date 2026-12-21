# Vue 3.3 的 TypeScript 改进

Vue 3.3 聚焦 `<script setup>` 与 TypeScript 的开发体验。本文记录 3.3 引入的语法，并标出后来发生变化的部分。

## 在 `defineProps` 中使用导入类型

从 Vue 3.3 起，`defineProps` 的类型参数可以引用导入类型，也支持部分复杂类型：

```typescript
// types.ts
export type BaseProps = {
  baseId: number
}
```

```vue
<script setup lang="ts">
import type { BaseProps } from './types'

defineProps<BaseProps & { msg: string }>()
</script>
```

类型到运行时 props 的转换依赖 AST 分析。需要完整类型检查的条件类型等复杂类型不能用于整个 props 对象；它们可以用于单个 prop 的类型。

## 泛型组件

Vue 3.3 起可以用 `<script setup>` 的 `generic` 属性声明泛型参数：

```vue
<script setup lang="ts" generic="T">
defineProps<{
  items: T[]
  selected: T
}>()
</script>
```

`generic` 的内容遵循 TypeScript 泛型参数语法，可以声明多个参数、约束和默认类型：

```vue
<script setup lang="ts" generic="T extends string | number, U extends Item">
import type { Item } from './types'

defineProps<{
  id: T
  list: U[]
}>()
</script>
```

`generic` 声明的是 TypeScript 类型参数。它只参与编译期检查，不会在运行时检查 prop 的实际值。

使用组件时，类型工具通常会根据传入的 props 推断泛型参数：

```vue
<script setup lang="ts">
import GenericSelect from './GenericSelect.vue'

type User = { id: number, name: string }
const users: User[] = []
const selectedUser: User = { id: 1, name: 'Ada' }
</script>

<template>
  <GenericSelect :items="users" :selected="selectedUser" />
</template>
```

若类型无法从 props 推断，可以用 `@vue-generic` 注释显式指定类型。该注释供 Vue 的类型工具读取，不会生成运行时代码：

```vue
<script setup lang="ts">
import GenericSelect from './GenericSelect.vue'

type User = { id: number, name: string }
const users: User[] = []
const selectedUser: User = { id: 1, name: 'Ada' }
</script>

<template>
  <!-- @vue-generic {User} -->
  <GenericSelect :items="users" :selected="selectedUser" />
</template>
```

泛型组件的模板引用也有特别的类型限制：`InstanceType<typeof GenericSelect>` 不适用。需要通过 `vue-component-type-helpers` 的 `ComponentExposed<typeof GenericSelect>` 获取暴露类型。更多例子见 Vue 官方文档的 [`<script setup>` Generics](https://vuejs.org/api/sfc-script-setup.html#generics) 章节。

## 更简洁的 `defineEmits` 类型

Vue 3.3 支持用具名元组声明事件参数。旧的调用签名写法仍然可用：

```vue
<script setup lang="ts">
const emit = defineEmits<{
  foo: [id: number]
  bar: [name: string, ...rest: any[]]
}>()
</script>
```

## 为插槽声明类型

Vue 3.3 起，`defineSlots` 可以为插槽名称和插槽 props 提供类型提示。它只接受类型参数，不接收运行时参数；返回类型目前不参与检查：

```vue
<script setup lang="ts">
defineSlots<{
  default?: (props: { msg: string }) => any
  item?: (props: { id: number }) => any
}>()
</script>
```

## props 解构的版本边界

原文把下面的写法描述成 Vue 3.3 默认支持，这是不准确的。3.3 曾提供实验性响应式 props 解构，需要在编译器配置中显式启用；Vue 3.5 起才默认启用。Vue 3.4 及更早版本默认解构出的变量不是响应式的。

```vue
<script setup lang="ts">
const { msg = 'hello' } = defineProps<{
  msg?: string
}>()
</script>
```

若项目使用 Vue 3.4 或更早版本并未启用实验选项，应保留 `props.msg` 访问，或用 `withDefaults(defineProps<Props>(), defaults)` 声明默认值。即使在 3.5+，把解构出的 prop 传给 watcher 或组合式函数时，也要用 getter 保留响应性，例如 `watch(() => msg, callback)`。
