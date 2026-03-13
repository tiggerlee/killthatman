+++
title = "LoveIt 测试文章"
date = 2026-03-13T10:15:00+08:00
draft = false
translationKey = "loveit-test-post"
description = "用于验证代码高亮、数学公式、表格、目录与 Mermaid 渲染。"
featuredImage = "/killthatman/images/posts/loveit-test-post/cover.png"
+++

这是一篇用于检查 LoveIt 主题效果的测试文章。

![LoveIt 测试文章题图](/killthatman/images/posts/loveit-test-post/cover.png)

## 代码块

下面是一段 Go 代码：

```go
package main

import "fmt"

func main() {
    nums := []int{1, 2, 3, 4, 5}
    total := 0
    for _, n := range nums {
        total += n
    }
    fmt.Println("sum =", total)
}
```

下面是一段 Python 代码：

```python
def fib(n: int) -> int:
    if n < 2:
        return n
    a, b = 0, 1
    for _ in range(2, n + 1):
        a, b = b, a + b
    return b


print(fib(10))
```

## 数学公式

行内公式示例：当 $n \to \infty$ 时，$\frac{1}{n} \to 0$。

块级公式示例：

$$
\\int_0^1 x^2 \\, dx = \\frac{1}{3}
$$

再来一个矩阵：

$$
A =
\\begin{bmatrix}
1 & 2 \\\\
3 & 4
\\end{bmatrix}
$$

## 表格

| 项目 | 说明 | 状态 |
| ---- | ---- | ---- |
| 代码高亮 | 多语言 fenced code block | 已开启 |
| 数学公式 | KaTeX 渲染 | 已开启 |
| 目录 | 自动生成目录 | 已开启 |

## 引用

> 如此生活三十年，直到大厦崩塌。

## Mermaid

```mermaid
flowchart TD
    A[写中文] --> B[翻译成英文]
    B --> C[发布文章]
    C --> D[继续写下一篇]
```

## 列表

1. 先看首页布局。
2. 再看代码块复制按钮。
3. 最后检查公式和 Mermaid 是否正常。
