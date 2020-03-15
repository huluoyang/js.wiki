1995年12月4日，Netscape Communications Corporation和Sun Microsystems通过联合新闻稿，发布了JavaScript [Netscape and Sun 1995;附录F]。在新闻稿中，JavaScript被描述为“面向对象的脚本语言”，可用于编写“能修改Java对象的属性和行为”的动态脚本。它能作为“Java的补充，简化网络程序的开发过程。” 两家公司试图在Java和JavaScript语言之间建立牢固的联系，即使它们的设计只是在表面上相似。然而，由于它们相似的名称和类似的编程语言风格，一直令外界混肴。

JavaScript，最开始被称为“LiveScript”，并且收录于Netscape Navigator 2.0的beta版本[Netscape 1995b]，在1995年9月首次向公众公开。该版本之后又有四个beta版本，直到1996年3月生产的Navigator 2.0发行版为止。发行版支持JavaScript 1.0。 Netscape Enterprise Server 2.0也在3月[Netscape 1996f]中发布，并将JavaScript 1.0集成到其LiveWire服务器端脚本组件中。

![figure2](https://github.com/huluoyang/js/blob/master/img/figure2.PNG)

Fig.2. Mocha控制台。Brendan Eich第一个Mocha样品是运行在“Mocha控制台”上， 这个控制台是在SGI UNI 工作台上的Netscape 2的pre-alpha版本。相同的Mocha控制台作为Netscape 2正式版本的一部分发布。它除了名称外，基本上没有变化。这个截图是在Windows 95上运行的Netscape 2.02。在浏览器地址栏中输入 _mocha:_ 来激活Mocha控制台-对于正式版Netscape 2，更改为输入 _javascript:_ ，但输入 _mocha：_ 仍然有效。激活控制台后，浏览器会打开一个含两个内嵌框的页面。将Mocha表达式输入到下面的文字内嵌框后，运算结果会显示在上面的内容内嵌框。此示例显示了调用内置警报功能，弹出窗口显示了表达式的运算结果。需要注意的是，原始的演示版本在弹出窗口中显示“Mocha Alert”，而不是“JavaScript Alert”。

JavaScript只是Netscape Navigator的一个相对较小的功能。因此，其开发受到整个Navigator 2.0计划的约束，而该计划要求在1995年8月冻结功能。JavaScript 1.0的所有功能实质上是八月份Mocha项目中，正在开发或即将开发的任务分支。即使Eich在整个Navigator 2.0发布过程中，不断修复Mocha项目中的错误，该Javascript 1.0的所有功能相对于设想的语言设计而言仍不完整，并且出现各种有问题和边缘案例的错误。Brendan Eich在1.0发行之前不久接受了[Shah 1996]的采访，他回应了JavaScript如何作为Java的延申和初始匆忙发行最初版本的原因：
> BE [Brendan Eich]：我希望它[JavaScri]可以由其他供应商根据我和Bill Joy正在研究的规范来实现。我希望看到它始终是轻量级的，但是在Web上随处可见，并且作为将HTML元素和操作与Java程序和其他组件结合的首选方式。
> 
> BE：...就我所知，最常见的用途是令页面更智能，更生动—例如，根据一天中的时间单击链接加载不同的URL。
> ...
> BE: 我相信一切都会苦尽甘来。尽管JavaScript仍然在探索中，而[Netscape] 2.0将包含许多烦人的小错误。但是我希望能找到这些错误的解决方法，而我与开发人员也花了很多时间寻找这些错误和它们的解决方法。2.1的版本将会包含修复这些错误，添加新功能并尝试令JavaScript在所有平台上保持一致。我不知道2.1何时会发布，但会保证它在明年秋天之前发布-我们对目前进展感到乐观。


