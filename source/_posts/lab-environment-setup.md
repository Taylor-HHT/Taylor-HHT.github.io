---
title: Setting Up My Lab Environment
date: 2023-10-07 10:23:21
updated: 2026-12-27 12:00:00
categories: Learning
tags: Environment Setup
description: The lab gave me a new computer, so here is a record of how I set up my environment.
alias: 2023/10/07/实验室环境搭建/index.html
---

The lab gave me a new computer, so here is a record of how I set up my environment.

<!-- more -->

### Connecting to the server

1.  Create a server account. You need to generate a public key first (from the command line).
2.  Connect to the server account with MobaXterm: fill in the configuration and the connection succeeds.
    - One problem here: I set a passphrase when generating the public key and kept getting "permission denied". It was probably a permission setting, so ask the administrator.

### Environment

Anaconda + VSCode

Why: Anaconda ships with Python and can manage environments; VSCode can connect to the server through an extension (PyCharm needs the paid Professional edition :cry:).

I followed a few tutorials step by step, and created separate PyTorch and TensorFlow environments in Anaconda (mind the CPU and GPU versions). But I forgot to save the tutorials 😅

### conda commands

**Create a virtual environment**: `yida_cv` is the name of my environment. Any name is fine, but it is best to pick one that tells you what the environment is for.
`conda create -n yida_cv python=3.6`

**Activate / switch to an environment**
`conda activate yida_cv`

**Leave it and go back to base**
`conda deactivate`

**List existing environments**
`conda env list`

**Delete an environment**
`conda remove -n yida_cv --all`

------------------------------------------------------------------------

More commands:
[https://blog.csdn.net/weixin_43312117/article/details/123431626](https://blog.csdn.net/weixin_43312117/article/details/123431626)
