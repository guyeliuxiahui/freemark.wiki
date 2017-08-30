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

>	1. 取简单数据类型数据
	使用EL表达式。
	${hello}

>	2. 包装数据类型
	模板：
	<html>
	<head>
	<title>${title}</title>
	</head>
	<body>
		<label>学号：</label>${student.id}<br>
		<label>姓名：</label>${student.name}<br>
		<label>住址：</label>${student.address}<br>
</body>
</html>



>	3历遍集合/数组
>	List<Person> persons = new ArrayList<Person>();
>	省略….

>	页面中内容

>	<#list persons as p>
>	${p.id}/${p.name}
>	</#list>

>	4获得当前迭代的索引
>	List<Person> list = new ArrayList<Person>();
>	获取当前选代的索引:<br/>
>	<#list persons as p>
>		${p_index}
>	</#list>



5模板中判断条件
<#if 判断条件>
<#else>
</#if>

逻辑运算符（==   !=   ||   &&）

6日期类型格式化
默认格式
1：date
${cur_time?date}
2：datetime
${cur_time?datetime}
3：time
${cur_time?time}

自定义格式
${cur_time?string("yyyy-MM-dd HH:mm:ss")}  

7处理null值
root.put(“val”,null);

解决办法
1:null 变 空串
${val!}     ${val!"这里是空"}
2:为Null时给默认值
${val!“我是默认值"}
3、<#if curdate ??>
	当前日期:${curdate?string("yyyy/MM/dd HH:mm:ss")}
	<#else>
	curdate属性为null
	</#if>
8Include
将另一个页面引入本页面时可用以下命令完成

<#include "/include/head.html">

## Freemarker优点
学习成本低 mvc分层 功能强大 宏
