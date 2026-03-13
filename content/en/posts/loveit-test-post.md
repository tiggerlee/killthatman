+++
title = "LoveIt Test Post"
date = 2026-03-13T10:15:00+08:00
draft = false
translationKey = "loveit-test-post"
description = "A sample post for checking code highlighting, math formulas, tables, table of contents, and Mermaid rendering."
featuredImage = "/killthatman/images/posts/loveit-test-post/cover.png"
+++

This post exists to verify how the LoveIt theme renders technical content.

![LoveIt test post cover](/killthatman/images/posts/loveit-test-post/cover.png)

## Code Blocks

Here is a Go snippet:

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

And here is a Python snippet:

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

## Math

Inline math example: as $n \to \infty$, we have $\frac{1}{n} \to 0$.

Block math example:

$$
\\int_0^1 x^2 \\, dx = \\frac{1}{3}
$$

And a matrix:

$$
A =
\\begin{bmatrix}
1 & 2 \\\\
3 & 4
\\end{bmatrix}
$$

## Table

| Item | Description | Status |
| ---- | ----------- | ------ |
| Code highlighting | Multi-language fenced code blocks | Enabled |
| Math formulas | Rendered by KaTeX | Enabled |
| Table of contents | Generated automatically | Enabled |

## Quote

> To live like this for thirty years, until the towers fall.

## Mermaid

```mermaid
flowchart TD
    A[Write in Chinese] --> B[Translate into English]
    B --> C[Publish the post]
    C --> D[Start the next one]
```

## Checklist

1. Check the homepage layout.
2. Inspect the copy button on code blocks.
3. Verify math formulas and Mermaid rendering.
