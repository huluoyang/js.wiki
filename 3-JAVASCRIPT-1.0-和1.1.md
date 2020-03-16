1995年12月4日，Netscape Communications Corporation和Sun Microsystems通过联合新闻稿，发布了JavaScript [Netscape and Sun 1995;附录F]。在新闻稿中，JavaScript被描述为“面向对象的脚本语言”，可用于编写“能修改Java对象的属性和行为”的动态脚本。它能作为“Java的补充，简化网络程序的开发过程。” 两家公司试图在Java和JavaScript语言之间建立牢固的联系，即使它们的设计只是在表面上相似。然而，由于它们相似的名称和类似的编程语言风格，一直令外界混肴。

![figure2](https://github.com/huluoyang/js/blob/master/img/figure2.PNG)

Fig.2. Mocha控制台。Brendan Eich第一个Mocha样品是运行在“Mocha控制台”上， 这个控制台是在SGI UNI 工作台上的Netscape 2的pre-alpha版本。相同的Mocha控制台作为Netscape 2正式版本的一部分发布。它除了名称外，基本上没有变化。这个截图是在Windows 95上运行的Netscape 2.02。在浏览器地址栏中输入 _mocha:_ 来激活Mocha控制台-对于正式版Netscape 2，更改为输入 _javascript:_ ，但输入 _mocha：_ 仍然有效。激活控制台后，浏览器会打开一个含两个内嵌框的页面。将Mocha表达式输入到下面的文字内嵌框后，运算结果会显示在上面的内容内嵌框。此示例显示了调用内置警报功能，弹出窗口显示了表达式的运算结果。需要注意的是，原始的演示版本在弹出窗口中显示“Mocha Alert”，而不是“JavaScript Alert”。

JavaScript，最开始被称为“LiveScript”，并且收录于Netscape Navigator 2.0的beta版本[Netscape 1995b]，在1995年9月首次向公众公开。该版本之后又有四个beta版本，直到1996年3月生产的Navigator 2.0发行版为止。发行版支持JavaScript 1.0。 Netscape Enterprise Server 2.0也在3月[Netscape 1996f]中发布，并将JavaScript 1.0集成到其LiveWire服务器端脚本组件中。

JavaScript只是Netscape Navigator的一个相对较小的功能。因此，其开发受到整个Navigator 2.0计划的限制，而该计划要求在1995年8月冻结功能。JavaScript 1.0的所有功能实质上是八月份Mocha项目中，正在开发或即将开发的任务分支。即使Eich在整个Navigator 2.0发布过程中，不断修复Mocha项目中的错误，该Javascript 1.0的所有功能相对于设想的语言设计而言仍不完整，并且出现各种有问题和边缘案例的错误。Brendan Eich在1.0发行之前不久接受了[Shah 1996]的采访，他回应了JavaScript如何作为Java的延申和初始匆忙发行最初版本的原因：
> BE [Brendan Eich]：我希望它[JavaScri]可以由其他供应商根据我和Bill Joy正在研究的规范来实现。我希望看到它始终是轻量级的，但是在Web上随处可见，并且作为将HTML元素和操作与Java程序和其他组件结合的首选方式。
> 
> BE：...就我所知，最常见的用途是令页面更智能，更生动—例如，根据一天中的时间单击链接加载不同的URL。
> ...
> BE: 我相信一切都会苦尽甘来。尽管JavaScript仍然在探索中，而[Netscape] 2.0将包含许多烦人的小错误。但是我希望能找到这些错误的解决方法，而我与开发人员也花了很多时间寻找这些错误和它们的解决方法。2.1的版本将会包含修复这些错误，添加新功能并尝试令JavaScript在所有平台上保持一致。我不知道2.1何时会发布，但会保证它在明年秋天之前发布-我们对目前进展感到乐观。

JavaScript 1.0 [Netscape 1996d]是动态类型语言，它支持数字，字符串和布尔；头等函数；以及对象数据类型。从语法上讲，JavaScript与Java一样，属于C语言的家族，其控制流语句是从C语言借用的，并且表达式语法包括大多数C的数字运算符。JavaScript 1.0有一个小的内置函数库。JavaScript 1.0源代码通常直接嵌入HTML文件中，但是内置库包含一个eval函数，该函数可以解析和读取JavaScript字符串值，而这个JavaScript字符串值是由JavaScript源代码编译的。JavaScript 1.0是一种非常精简的语言。图3总结了一些当时缺少的功能。现在的JavaScript程序员可能会对缺失这些功能感到惊讶。

1996年初，开始开发“ Atlas”（Netscape 1996g），该代号是1996年8月以Netscape Navigator 3.0的形式发布的。Brendan Eich可以继续开发在1995年8月2.0版中被搁置的未完成功能和缺失的功能。直到在Navigator 3.0中发布的JavaScript 1.1 [Netscape 1996a，e]，JavaScript的定义和开发才得以完成。接下来的小节，将为您概述JavaScript 1.0 / 1.1语言的设计大纲。


