## 重要

`catch` 内一定要加 `console.error(error)`，不然 `try` 块里出现 BUG 时你会想哭的

示例代码：

```javascript
try {
...
} catch (error) {
  console.error(error)
}
```

_谁加谁知道，加了都说好_