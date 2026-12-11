---
title: "Hello, world"
tags: [meta]
---

This is a sample post. Every post is a Markdown file in `_posts/`, named
`YYYY-MM-DD-some-title.md`, with a small header (front matter) at the top.
Delete this one once you've written your own.

## Math

Inline math goes between dollar signs: Euler's identity $e^{i\pi} + 1 = 0$.
Double dollars work inline too and are the safer choice for anything with
backslashes or underscores: $$\sum_{n=1}^\infty \frac{1}{n^2} = \frac{\pi^2}{6}$$.

A `$$ ... $$` block on its own paragraph is displayed:

$$
\int_{-\infty}^{\infty} e^{-x^2}\,dx = \sqrt{\pi}
$$

Multi-line, aligned, with an equation number:

$$
\begin{aligned}
\nabla \cdot \mathbf{E} &= \frac{\rho}{\varepsilon_0} \\
\nabla \times \mathbf{B} - \frac{1}{c^2}\frac{\partial \mathbf{E}}{\partial t} &= \mu_0 \mathbf{J}
\end{aligned}
\tag{1}
$$

Custom macros live in `_includes/mathjax.html`, so $$f\colon \R \to \N$$ works.

## Code

```python
def fib(n):
    """Return the n-th Fibonacci number."""
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a
```

## Everything else

> Blockquotes, **bold**, *italic*, [links](https://jekyllrb.com),
> lists, tables and images all work as usual.

| Symbol     | Meaning           |
|------------|-------------------|
| $\alpha$   | learning rate     |
| $\lambda$  | regularization    |
