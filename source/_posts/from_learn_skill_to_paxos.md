---
title: 从 Learn skill 到 paxos 教程
date: 2026-12-04 15:27:32
tags:
    - ai
    - paxos
    - learn
toc: true
---


Paxos 是分布式一致性协议的一种算法，本文介绍下刚撰写的一个动手实现并理解 paxos 算法的教程，[教程地址](https://www.klion26.com/paxos_from_scratch/)

<!-- more -->

在前文 [AI 时代以慢打快之 Learn coach skill](https://mp.weixin.qq.com/s/k7-xJPto0f3n3zdud0nDmw) 完成之后，想验证下具体的效果，其中一个就是挑选了 paxos 算法，paxos 不太容易理解，本人在学习之前基本对 paxos 无了解，刚好可以测试验证一下。最终在 AI 的帮助下，能够理解并推导 paxos 中的状态，最终撰写了一个小册子, 也就是 [paxos from scratch](https://www.klion26.com/paxos_from_scratch/)。

learn skill 能基本达到我想要的目的：让学习者「真正」学会一个知识，而不是「觉得」自己学会了。这个 skill 会包括
- 认知科学理论
- 知识测验理论

其中认知科学理论是为了让学习者能够更容易的做「学习」这个事情，而知识测验理论，则是为了验证「真正」学会了, 因此在学习的过程中，会变着法的做一些测试验证。


而 [paxos from scratch](https://www.klion26.com/paxos_from_scratch/) 这个小册子，则主要是将学到的 paxos 进行输出，希望后来者能够通过学习这个小册子理解 paxos，也让自己能够走一边撰写小册子的流程，其中小册子的的撰写参考 [Build a Typed Database Expression Engine in Rust](https://skyzh.github.io/type-exercise-in-rust/)

