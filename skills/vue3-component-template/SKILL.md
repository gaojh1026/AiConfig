---
name: vue3-component-template
description: Generates Vue 3 component templates using TypeScript and Less. Use when the user asks for a “Vue3 组件模版”, “生成/创建 .vue 组件”, or mentions Vue3 + TS + Less in the request.
---

# Vue3 + Less + TS 组件模版生成

## 使用场景
- 用户明确要求生成/创建 Vue3 组件模版
- 用户提到 `.vue`，并同时提到 Vue3 / TypeScript / Less（或需要 Less 样式）

## 生成目标
输出**仅包含一个** `.vue` 文件的完整代码（从 `<template>` 到 `<style lang="less" scoped>`）。

## 代码约定（必须遵循）
1. 使用 `<script setup lang="ts">`（Composition API）
2. 使用 `<style lang="less" scoped>`，并采用 BEM 命名
3. `props` / `emits` 必须有明确 TypeScript 类型（避免 `any`）
4. 若用户未提供 `props` / `emits` 细节：
   - `props`：生成空 `interface Props {}`，保留注释 `// TODO: define props`
   - `emits`：默认不生成 `defineEmits`（除非用户明确提出事件需求）
5. 组件结构使用语义化标签与基础可访问性（如需要表单输入，则必须有 `label`）

## 组件内容构建步骤
1. 解析用户信息：组件名（如提供）、props/emits/slots（如提供）、需要的交互（如按钮点击、表单等）
2. 生成类型：
   - `interface Props` 根据用户给出的字段生成（全部字段显式类型，必要时设为可选）
   - 若用户提供默认值：使用 `withDefaults(defineProps<Props>(), { ... })`
   - 若用户提供事件：为 `defineEmits<...>()` 生成严格的事件签名
3. 生成模板与样式：
   - 模板使用一个根区块（例如 `section`），根元素 class 使用 BEM block 命名（例如 `.c-xxx`）
   - 样式包含至少：根区块布局、一个示例子元素（如 `__header` 或 `__content`）

## 输出格式（示例）
只输出 `.vue` 文件内容，例如：

```vue
<template>
  <!-- ... -->
</template>

<script setup lang="ts">
// ... types / props / logic ...
</script>

<style lang="less" scoped>
// ... bem styles ...
</style>
```

