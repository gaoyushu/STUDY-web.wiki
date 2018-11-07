---
## Concent
* [3-1 函数的定义和调用](3-1-函数的定义和调用)
* [3-2 函数的参数和返回值](3-2-函数的参数和返回值)
* [3-3 函数的嵌套](3-3-函数的嵌套)
* [3-4 事件及事件处理](3-4-事件及事件处理)
---
## 3-1 函数的定义和调用
  > 函数是完成特定功能的一段代码  
  > 函数要素：函数名 && 参数 && 返回值  
  > 函数分类：内置函数 / 自定义函数  
  * 定义函数  
    * 关键字 function  
      >     function funName([arg1, arg2,...]){  
      >           functionBody;  
      >           return returnValue(choice);  
      >     }  
    * 函数表达式
      >     var funName = function([arg1, arg2,...]){  
      >           functionBody;  
      >           return returnValue(choice);  
      >     }  
    * 匿名函数
      >     //小括号立即调用
      >     (function(name){
      >           alert('hello,' + name + "!");
      >     })('Mike');
      >     //赋值给变量调用
      >     window.onload = function{
      >           alert('hello');
      >     };
  * 函数调用
    > 直接调用 / 事件中调用  
    > `function funName([arg1, arg2,..]) `
  * 注意事项
    > 1.函数名必须是合法的标识符
    > 2.最好每个函数只能实现一种功能
    > 3.常用或先用的函数应放在整个JS代码的前面

## 3-2 函数的参数和返回值
