---
## Contents
* [1-1 JavaScript简介](#1-1-javascript简介)
* [1-2 JavaScript优缺点](#2-1-javascript优缺点)
* [1-3 JavaScript基本用法](#3-1-javascript基本用法)
---

## 1-1 JavaScript简介
### 1-1.1 JavaScript  
> 一种基于对象和事件驱动并具有安全性能的计算机客户端脚本语言，主要在web浏览器解释执行。   

* **关于四个基本点**  
  * 基于对象 JS已经定义封装好了很多对象 直接使用即可 所以“基于”对象  
  * 事件驱动 时间、触发等等  
  * 安全性能 页面基于浏览器 不会直接访问底层  不需要编译  
  * 脚本语言 基本都是解释类型的语言 写小程序 开发快  

* **关于JavaScript / HTML / CSS**  
  * HTML（Hyper Text Markup Language）超文本标记语言  
    > 控制页面结构  
  * CSS（Cascading Style Sheets）层叠样式表
    > 控制页面样式  
  * JavaScript  
    > 控制页面行为（动态特效 / 与用户交互）

* **关于JavaScript / Java**
  * JavaScript:
    > 一种基于对象和事件驱动并具有安全性能的计算机客户端脚本语言，主要在web浏览器解释执行。   
  * JAVA：  
    > 一种静态面向对象的编程语言，需要“编写-编译-链接-运行”。  
  * 相同之处：
    > 两者语法都与C语言相似  
    > 两者都是面向对象的（虽然实现的方式略有不同）
    > JavaScript 在设计时参照了Java的命名规则  
  * 不同之处：
    > JavaScript是动态类型语言，而Java是静态类型语言  
    > JavaScript是弱类型的，Java属于强类型  
    > JavaScript的面向对象是基于原型的（prototype-based）实现的，Java是基于类（class-based）的  
    > **JavaScript只需要“编写-运行”，而Java需要 “编写-编译-链接-运行”**  
## 1-2 JavaScript优缺点  
  * 五大优点
    > 1.动态类型：不用给变量指定数据类型  
    > 2.弱类型：一个变量可以赋不同类型的值  
    > 3.简单性：解释型语言，不需要编译，方便调试  
    > 4.跨平台性：依赖浏览器本身，与操作环境无关  
    > 5.必要性：主流浏览器统一支持的语言  
  * 一个缺点：
    > 兼容性差：因为依赖于浏览器执行，所以受各浏览器影响，兼容性较差

## 1-3 JavaScript基本用法
  * 内部JS
    *     <script type="text/javascript">（内部JS内容）</script>  
    * 位置
      > <head>标签中  
      > <body>标签后
  * 外部JS
    *     <script type="text/javascript" scr="demo.js"></script>
    * 位置：<head>标签中  
    * 有利于结构和行为的分离  