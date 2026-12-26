---
title: Markdown Syntax
date: 2023-09-11 09:39:06
updated: 2026-12-27 12:00:00
categories: Learning
tags:
  - Markdown
  - Syntax
  - Tutorial
description: Let's have some fun learning Markdown~
alias: 2023/09/11/markdown语法/index.html
---

Let's have some fun learning Markdown~

<!-- more -->

References: [Markdown basic syntax](https://markdown.com.cn/basic-syntax/) and the video [Master Markdown in 8 minutes](https://www.bilibili.com/video/BV1JA411h7Gw/).

## **1. Put hash signs before a heading**

*PS: there are six levels*

### Subheading

#### Sub-subheading

## **2. Two asterisks for bold, one for italic; plus underline, highlight and emoji**

This is **bold**
This is *italic*
This is ***bold and italic***

++Underline++

`==Highlighted text==`

:smile::joy:

## **3. A greater-than sign for quotes, several for nested quotes**

> Quote
>
> > Nested quote

## **4. Numbers for ordered lists, dashes for unordered lists, tab to nest**

1.  Ordered list
2.  Ordered list 2

- Unordered list
- Unordered list 2
  - Nested

## **5. Square brackets and parentheses for images and links**

- An image from the web ![pic, test_picture](https://alifei04.cfp.cn/creative/vcg/veer/1600water/veer-303764513.jpg "from veer.com")
- This is a link: [Markdown syntax](https://markdown.com.cn/)
- Links with a title: [Markdown syntax](https://markdown.com.cn/ "official Markdown site"), [Markdown syntax](https://markdown.com.cn/ "official Markdown site"), [Markdown syntax](https://markdown.com.cn/ "official Markdown site")
- Jump to a section: see [Heading 1](#1-Put-hash-signs-before-a-heading)
- A local image ![background](/images/background.jpg)

## **6. Backticks for code**

Inline code example: `nano`

``` c
#include<iostream>
using namespace std;
int main()
```

``` python
a = 2
print(a)
```

## **7. LaTeX for math, plus subscripts and superscripts**

$$
\frac{\partial f}{\partial x}
$$

$\theta=x^2$

H~2~O, X^2^

## **8. Escape characters**

Put a backslash in front of the character: \\

## **9. A blank line plus dashes for a horizontal rule**

text1

------------------------------------------------------------------------

text2

------------------------------------------------------------------------

## **10. Square brackets for task lists**

*PS: leave a space inside the brackets and another one after them*

- [ ] Task 1
- [x] Task 2

## **11. Tables**

| name   | age | grade |
|:-------|----:|:-----:|
| Taylor |  22 |  98   |
| Mike   |  22 |  100  |

## **12. Footnotes**

Learning Markdown[^markdown]

[^markdown]: A lightweight markup language for writing notes on the web.

## 13. Embedded content

Just insert an iframe.
