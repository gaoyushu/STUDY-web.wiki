---
Contents
* [2-1 JavaScript变量及内置数据类型](#2-1-JavaScript变量及内置数据类型)
* [2-2 JavaScript基础语法](#2-2-JavaScript基础语法)  
---
## 2-1 JavaScript变量及内置数据类型
### 2-1.1 变量
  * 变量定义
    > 变量就是储存单元
  * 变量声明
    > var 关键字创建变量  
    > JS为动态类型语言 -> 不需要指明数据类型  
  * 变量命名  
    > 区分大小写
    > 以 字母 / _ / $ 开头  
    > 不能是关键字或保留字  
      > do / instanceof / throw / try / debugger* / new / finally  
### 2-1.2 原始数据类型
   * 五种原始数据类型
     > Number / String / Boolean / Undefined / Null
   * Number
     > 数值 / NaN  
     > eg：1 / NaN  
     * NaN
       > 表示一个没有意义、不正确的数
       > NaN != NaN
     * isNaN
       > 检测参数是否为NaN
       > eg：`isNaN("123abc");  //true`
   * String
     > '' / ""    
     > eg：'a' / 'Glunoke' / "Glunoke" / "1" / "123"  
   * Boolean  
     > true / false    
     > eg：`var a = true; typedef(a);  //boolean`
   * Undefined  
     > undefined    
     > eg：`var a; typeof(a);   //undefined`
   * Null
     > null（null != ("") && null != 0）  
     > `var a = null; typeof(a);  //object;`（[why](https://blog.csdn.net/qq_36689178/article/details/81503605)）
### 2-1.3 运算
  * 运算符
    > 1./ 除法 只有一个斜杠 与C语言不同   
    > 2.+ 数值加法 / 链接字符串 会将number隐式转换为string    
    > 3.- 数值减法 会将string隐式转换为number 可能出现转换为NaN情况    
    > 4.=== 值和类型都相等则为true  
  * 数据类型转换
    * 两种转换方式  
      > 隐式转换：+-（转换为String） / !!（转换为Boolean）   
      > 显式转换：全局函数  
    * 转换为布尔类型
      > 隐式转换：false：0 / NaN / undefind / null / ""  
      > 显式转换：Boolean()  
    * 转换为数值类型
      > 隐式转换：undefind -> NaN / null -> 0 / "1a" -> NaN  
      > 显示转换：parseInt() / parseFloat / Number  
    * 转换为字符串类型
      > 隐式转换：转换为他们原本的样子 比如 NaN -> "NaN"  
      > 显式转换：String()  
  * 运算规则
    > 1.+ 左右出现字符串时，作为字符串链接运算符使用    
    > 2.加减乘除 左右出现字符串或布尔类型时，转换为数值类型  
    > 3.比较运算符 左右出现字符串或布尔类型时，转换为数值类型  
    > 4.逻辑运算符 将数值类型转换为布尔类型  
## 2-2 基础语法
  * 语句和语句块
  * 输出内容的三种方式
    > `document.write()` 页面输出内容（可以是标记也可以是纯文本）  
    > `console.log()` 控制台输出  
    > `alert()` 弹出框输出  
  * 注释写法
    > 单行注释：//
    > 多行注释：/* */  
## 2-3 流程控制结构
  * 程序 = 数据 + 算法  
  * 顺序 / 分支 / 循环
  * 注意点
    > 1.`switch(a){case "A": (..); break; default:(..);}`  
    > 2.`for(var i = 0; i < n; i++)`是被允许的