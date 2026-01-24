## 简介

Somni 的着色器源文件以 .somnish (somni shader) 为后缀。

其中编写的是一种以 GLSL 为基础实现的方言，下文中将以文件名后缀（Somnish）为暂定名称。

## Somnish 内置语法

TODO

## 预处理指令

| 预处理命令 | 介绍 |
|---|---|
| `#include "<filename>"` | 包含源文件，可填写绝对路径、虚拟路径、相对路径，<br>若填写相对路径且相对路径下无对应文件，则会到 `ENGINE> shaders/common/` 处进一步查找 |
| `#region_push` | 将当前区域设定入栈 |
| `#region_pop` | 设定并出栈区域设定 |
| `#pragma once` | 避免该文件被多次包含 |
| `#pragma scoped` | 该文件在包含结束后，区域设定切换回到包含前的状态，<br>具体实现方式为`#pragma scoped`一行替换为`#region_push`，并在此次包含的结尾追加`#region_pop` |

## 区域

使用如下预处理命令来设定后续代码的区域，

区域编写顺序无要求，最后产生的结果都将是恒定的。

| 预处理命令 | 介绍 |
|---|---|
| `#somnish` | Somnish 内置语法区，<br>此为默认区域，即未设定任何区域属性时会自动视为该区域 |
| `#vertex` | 顶点着色器 |
| `#fragment` | 片段着色器 |
| `#shared` | 顶点着色器与片段着色器共享代码，<br>例如一些二者共同需要的函数。|