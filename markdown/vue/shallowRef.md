# 使用 `shallowRef`

`shallowRef()` 是 `ref()` 的浅层版本。它不会把内部对象转换成深层响应式对象，只有 `.value` 的读写会被追踪。

```vue
<script setup>
import { shallowRef } from 'vue'

const state = shallowRef({ count: 1 })

state.value.count = 2 // 不会触发依赖更新
state.value = { count: 2 } // 会触发依赖更新
</script>
```

`shallowRef()` 适合大型不可变数据，以及接入外部状态系统。若确实要原地修改内部对象，可以在修改后调用 `triggerRef()`：

```vue
<script setup>
import { shallowRef, triggerRef } from 'vue'

const state = shallowRef({ count: 1 })

state.value.count++
triggerRef(state) // 手动通知依赖 state 的 effect
</script>
```

`shallowRef()` 可以作为构建自定义状态工具的基础，但它本身不是 Vue 提供的 signal API。自定义 setter 还需要定义函数更新、相等性判断和通知规则；没有这些需求时，直接使用 `shallowRef()` 更清楚。
