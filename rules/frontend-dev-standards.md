---
description: 前端开发规范（TypeScript/React/UI）
globs: "**/*.{ts,tsx,js,jsx,css,scss}"
alwaysApply: true
---

# 前端开发规范

- TypeScript：尽量避免 `any`；关键数据使用显式类型；导出的函数/组件在必要时补充 JSDoc（含 `@param` / `@returns`）。
- React：优先函数组件与 hooks；hooks 只在顶层调用；`useEffect` 依赖数组完整；可复用逻辑抽成自定义 hook。
- 命名：变量/函数 `camelCase`；组件 `PascalCase`；常量 `UPPER_SNAKE_CASE`；保持文件名与主要导出一致。
- 代码可读性：使用 guard clause 降低嵌套；复杂逻辑用简短注释说明“原因/约束”，避免无意义注释。
- 错误处理：异步流程不吞异常；捕获错误时附带上下文并向上抛出或转换为可理解的 UI 提示。
- 可访问性：优先语义化标签（如 `button`, `label`）；表单输入必须有对应 `label`；必要时使用 `aria-*`。
- 边界处理：始终覆盖加载态/空态/错误态；对用户输入做校验与防御式处理。

```tsx
// 示例：语义化与类型清晰
export function PrimaryButton(props: {
  onClick: () => void;
  children: React.ReactNode;
}) {
  return (
    <button type="button" onClick={props.onClick}>
      {props.children}
    </button>
  );
}
```

这是仓库的
