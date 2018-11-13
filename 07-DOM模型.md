---
## contents
 
---
## DOM简介
> 文档对象类型  
  * DOM分类
    > 核心DOM：用于任何结构化文档的标准模型  
    > HTML DOM：用于HTML文档的标准模型  
    > XML DOM：用于XML文档的标准模型  
  * DOM作用
    > 访问 / 增加 / 删除 / 修改 文档内容 包含 元素 / 属性 / 文本
## DOM树和DOM节点
  * 特性
    > DOM将HTML文档抽象为树形结构，这棵树为DOM树  
    > HTML中的每一项内容都可以在DOM树中找到  
    > 对文档的内容的操作即对DOM树的操作
  * HTML文档中的所有内容都是结点
    * 文档节点 
      > 
    * 元素节点  
      > HTML开始标签中的属性为元素节点对象的属性
      > HTML开始标签中的时间属性为元素节点的方法
    * 文本节点 
      > 换行、空格也属于文本节点
    * 属性节点 
      > 
    * 注释节点  
  * 节点关系
    > 根节点 / 父节点 / 子节点 / 同胞节点  
    > 注意：根节点没有父节点
## DOM操作
#### 访问
  * 访问DOM节点
    > JS解释器会为载入的每个HTML文档创建一个对应的document对象  
    > 通过使用document对象，可以从脚本中对HTML页面中的所有节点进行访问  
  * 访问元素节点
    * 直接获取节点（直接获取一组）
      > 通过**id**属性获得节点     `document.getElementById()`  
      > 通过**标签名**获得所有同名标签  `document.getElementsByTagName()`  
      > 通过**类名**获得所有类名相同的标签    `document.getElementsByClassName()`
      * 具体访问某一个值 -> 用for循环（类似数组 但不是数组） `document.write(p[i].innerHTML)//eg`
    * 节点关系获取
      * 父节点 -> 子节点  
        * childNodes
          > 返回节点的子节点集合 之后可以通过循环或索引找到需要的元素节点  
          > `document.getElementByld("myList").childNodes`   
          > `document.getElementByld("myList").childNodes[0]`    
        * children
          > 返回节点所有元素子节点集合  
          > `document.getElementByld("myList").children`  
          > `document.getElementByld("myList").children[0]`    
        * firstChild / lastChild
          > 返回指定节点的**首个（最后一个）子节点** 可递归使用获得更深层次节点  
          > `document.getElementByld("myList").firstChild`  
        * firstElementChild / lastElementChild
          > 返回指定节点的**首个（最后一个）元素子节点**
          > `document.getElementByld("myList").firstElementChild`  
      * 子节点 -> 父节点  
        * parentNode / parentElement（加上Element可以找到节点的数值）
      * 前后兄弟节点
        * perviousSibling / perviousElementSibling
          > 返回指定节点紧跟的前一个（元素）兄弟节点  
          > `document.getElementByld("item").previousSibling`  
        * nextSibling / nextElementSibling
    * 特殊元素节点
      * HTML元素
        > `document.documentElement`  
        > 返回HTML结构
      * head元素
        > `document.head`  
        > 返回head结构
      * body元素
        > `document.body`  
        > 返回body结构

