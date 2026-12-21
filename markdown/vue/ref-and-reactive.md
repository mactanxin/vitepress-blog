# ref 和 reactive

Vue 推荐用 `ref()` 声明组合式 API 中的响应式状态。参数可以是原始值，也可以是对象或数组。对象和数组会被深层转换为响应式对象。

```vue
<script setup>
import { ref } from 'vue'

const users = ref(['zhangsan', 'lisi'])
console.log(users.value)
</script>
```

统一用 `ref` 声明状态，可以减少在 `ref`、`reactive` 和普通对象之间切换时的判断。代价是在 JavaScript 和 TypeScript 中读写 `.value`。

`ref` 适合原始值，也适合需要整体替换的对象。`reactive` 只接受对象，且不能直接替换代理对象而保留原有响应式连接。

## 在不同位置读取 ref

`watch` 可以直接监听 ref。回调参数是 ref 当前保存的值，不需要再读 `.value`。

```vue
<script setup>
import { ref, watch } from 'vue'

const counter = ref(0)

watch(counter, count => {
  console.log(count)
})
</script>
```

模板会自动解包顶层 ref：

```vue
<template>
  <button @click="counter += 1">Counter is {{ counter }}</button>
</template>
```

深层 `reactive` 对象的属性若是 ref，读取属性时会自动解包：

```vue
<script setup>
import { reactive, ref } from 'vue'

const name = ref('zhangsan')
const user = reactive({ name, age: 18 })

user.name // 'zhangsan'
user.name = 'lisi' // 同时更新 name.value
</script>
```

这个解包规则不适用于响应式数组的元素或 `Map` 等集合中的 ref。模板也只会自动解包顶层属性；例如 `object.id` 若是 ref，在表达式中仍是 ref。

## `unref`

`unref()` 接受 ref 或普通值，并返回其内部值或原值。它适合参数类型为 `T | Ref<T>` 的工具函数；不要用 `any` 抹掉参数类型。

其行为相当于：

```typescript
import { isRef } from 'vue'
import type { Ref } from 'vue'

function unref<T>(r: Ref<T> | T): T {
  return isRef(r) ? r.value : r
}
```

例如：

```typescript
import { unref } from 'vue'
import type { Ref } from 'vue'

function myTool<T>(value: T | Ref<T>): T {
  return unref(value)
}
```

## 用 `MaybeRef` 接受动态参数

Vue 导出 `MaybeRef<T>` 类型，表示普通值或 ref。把 `unref()` 放在 `computed()` 的 getter 中，可以在参数是 ref 时跟踪变化：

```typescript
import { computed, unref } from 'vue'
import type { MaybeRef } from 'vue'

export function useTimeAgo(time: MaybeRef<Date | number | string>) {
  return computed(() => someFormatting(unref(time)))
}
```

## 把 ref 传给 `ref()`

如果参数本身已经是 ref，`ref()` 会返回同一个 ref：

```vue
<script setup>
import { ref } from 'vue'

const name = ref('zhangsan')
const anotherName = ref(name)

name === anotherName // true
</script>
```

## 把 computed ref 交给组合式函数

组合式函数可以接收 computed ref，并在其值变化时继续读取最新值。例如 VueUse 的 `useTitle` 接受 ref：

```typescript
import { computed, ref } from 'vue'
import { useTitle } from '@vueuse/core'

const name = ref('Hello')
const title = computed(() => `${name.value} my friend`)

useTitle(title)
name.value = 'hi' // 页面标题随 computed 值更新
```

## 组合式函数返回 ref

组合式函数可以返回多个 ref。解构这些 ref 不会丢失响应性；也可以把它们放入深层 `reactive` 对象，让属性访问自动解包：

```vue
<script setup>
import { reactive, ref } from 'vue'

function useMouse() {
  return {
    x: ref(0),
    y: ref(0),
  }
}

const position = useMouse()
const { x, y } = position
const mouse = reactive(position)

mouse.x === x.value // true
</script>
```

## 接收 ref 作为函数参数

普通函数接收数字时只计算一次：

```typescript
function add(a: number, b: number) {
  return a + b
}
```

要让结果随输入变化，可以接收 ref 并返回 `computed`：

```typescript
import { computed, ref } from 'vue'
import type { ComputedRef, Ref } from 'vue'

function add(a: Ref<number>, b: Ref<number>): ComputedRef<number> {
  return computed(() => a.value + b.value)
}

const a = ref(1)
const b = ref(2)
const c = add(a, b)

a.value = 3 // c.value 现在是 5
```

当 `a` 或 `b` 的值变化时，computed 会重新计算。读取 `c.value` 或在模板中使用 `c` 时会得到最新结果。
