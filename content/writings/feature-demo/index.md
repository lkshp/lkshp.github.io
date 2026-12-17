---
title: "Feature demo (delete me)"
subtitle: "Math, code, images, video and tables: everything the site supports"
date: 2026-10-11
toc: true
---

A throwaway page showing every markdown feature the site supports. Delete the whole `feature-demo` folder once you've seen how it works.

## Math

Inline: the Itô isometry says $E\left[\left(\int_0^T f\,dW_t\right)^2\right] = E\left[\int_0^T f^2\,dt\right]$, and $a<b$ and $x \& y$ also work. A literal dollar sign needs a backslash: it costs \$5 and \$10.

Display:

$$
dS_t = \mu S_t\,dt + \sigma S_t\,dW_t
$$

## Code

```python
def black_scholes_call(S, K, T, r, sigma):
    from math import log, sqrt, exp
    from statistics import NormalDist
    N = NormalDist().cdf
    d1 = (log(S / K) + (r + sigma**2 / 2) * T) / (sigma * sqrt(T))
    d2 = d1 - sigma * sqrt(T)
    return S * N(d1) - K * exp(-r * T) * N(d2)
```

## Image (page bundle)

This image sits in the same folder as this `index.md`, so the path is just the file name. VS Code's preview shows it too.

![A simple diagram](diagram.svg)

## YouTube

{{< youtube dQw4w9WgXcQ >}}

## Table

| Thing | Where it goes |
|-------|---------------|
| Image used by one page | next to that page's `index.md` |
| Image used in many pages | `static/images/` |
