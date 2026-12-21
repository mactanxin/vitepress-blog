# 在 Vue 项目中使用 Fetch

浏览器提供全局 `fetch()`，Vue 核心本身没有名为 `useFetch` 的 API。Nuxt 和 VueUse 等库提供了各自的 `useFetch` 组合式函数；本文讨论的是原生 Fetch API。

`fetch()` 不需要额外安装依赖，适合直接发送请求。Axios 则提供拦截器、自动 JSON 转换、请求取消等封装能力。两者的选择取决于项目是否需要这些能力；`fetch` 并不总是更简洁，也不一定能直接替换项目中的 Axios 封装。

## 检查 HTTP 状态

`fetch()` 返回 Promise。网络错误或请求无法完成时 Promise 会拒绝；服务器返回 `404` 或 `500` 时，Promise 仍会兑现为 `Response`。读取响应体前要检查 `response.ok`，并选择对应的解析方法：

```typescript
async function getData() {
  const response = await fetch('https://example.com/data.json')

  if (!response.ok) {
    throw new Error(`HTTP ${response.status}`)
  }

  return response.json()
}
```

`response.json()` 本身也是异步操作。无效 JSON 会导致它返回的 Promise 拒绝，因此调用方仍需处理解析错误。

## 在组件中使用

Vue 组件可以在事件处理函数或组合式函数中调用 `fetch()`，再把结果写入响应式状态。下面只展示基本流程；生产代码还应按页面需求处理加载状态、错误状态、请求竞态和组件卸载后的更新：

```vue
<script setup lang="ts">
import { ref } from 'vue'

type User = { id: number, name: string }

const users = ref<User[]>([])
const error = ref<Error | null>(null)

async function loadUsers() {
  error.value = null

  try {
    const response = await fetch('/api/users')
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`)
    }

    users.value = await response.json() as User[]
  } catch (cause) {
    error.value = cause instanceof Error ? cause : new Error(String(cause))
  }
}
</script>
```

这里的 `fetch()` 是 Web API，不是 Vue 响应式 API。若希望复用请求状态和取消逻辑，可以选择已有的组合式函数库，或按项目约定封装自己的请求函数。
