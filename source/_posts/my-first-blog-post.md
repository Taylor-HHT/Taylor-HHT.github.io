---
title: My First Blog Post
date: 2023-10-05 00:09:47
updated: 2026-12-27 12:00:00
categories: Learning
tags: Linux
description: Mostly a record of Linux commands~
alias: 2023/10/05/我的第一篇博客/index.html
---

Mostly a record of Linux commands~

<!-- more -->

## My first blog post

Main reference 🔗: [Building a personal blog from scratch (very detailed) - Zhihu](https://zhuanlan.zhihu.com/p/102592286)

Thank you!

### Using git

Open git bash in the root folder of the blog.

| Command                | What it does                                                      |
|------------------------|-------------------------------------------------------------------|
| hexo s                 | server: preview the post locally after writing it, then deploy    |
| hexo clean             | clean: not needed every time                                      |
| hexo g                 | generate                                                          |
| hexo d                 | deploy                                                            |
| hexo new "My New Post" | create a new post                                                 |

### Using Linux commands: vim

While learning, I noticed that some experts read and write files in Linux at lightning speed (respect), while I only knew how to open the file explorer.

So here are some Linux commands for working with files:

``` text
## for example
pwd       ## show the current path
ls -l
cd themes/
cd ..     ## go back up one level
vim congfig.yml

## typing
i   ## insert: after pressing i you can edit the file
esc    ## leave insert mode

# save without leaving vi
:w    ## note: the colon cannot be left out

## save and quit vi
:wq

## quit vi without saving changes
:q!

## save under another file name
:w filename

## save into an existing file and overwrite it
:w! filename

## jumping around
shift + g  ## go to the last line
gg         ## go to the first line
```
