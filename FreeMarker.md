## FreeMarker 简介
FreeMarker 是一款模板引擎：基于模板和数据生成输出文本的通用工具。 它不是面向最终用户的，而是一个Java类库，是一款程序员可以嵌入他们所开发产品的组件。

![](http://freemarker.foofun.cn/figures/overview.png)


模板编写为FreeMarker Template Language (FTL)。Freemarker模板文件(*.ftl)的基本组成部分

 1. 文本：直接输出的内容部分
 2. 注释：不会输出的内容，格式为 <#--  注释内容  -->
 3. 取值(插值)：代替输出数据模型的部分，格式为${数据模型}或#{数据模型}
 4. ftl指令： Freemarker指令，类似于HTML标记。  
             内建指令：开始标签:<#directivename parameter>   结束标签:</#directivename>    空标签:<#directivename parameter/>        
             自定义指令：开始标签:<@directivename parameter>      结束标签: </@directivename>  空标签:<@directivename parameter/> 
                                  
## Freemarker语法及使用方法

  http://www.cnblogs.com/JealousGirl/p/6914122.html

## Freemarker优点
学习成本低 mvc分层 功能强大 宏
