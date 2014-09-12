### **Selenium webdriver学习过程中遇到的问题**

**1、上传图片，上传文件，selenium不能处理windows窗口，一直不能上传成功**

解决办法：selenium不能处理windows窗口，它能提供的方法就是，把图片或者文件的地址用sendkeys传给【上传文件/图片】控件。然而很多网页里面，程序员都把【上传文件/图片】的控件都写成隐藏的，然后写一些好看的或者需求要求的样式来实现控件的功能。解决这个问题，就得先把隐藏的空间写成可视的。用以下代码实现。

`JavascriptExecutor j= (JavascriptExecutor)driver;`

`j.executeScript("document.getElementById(\"icon-url\").style.opacity=\"1\";");`

`j.executeScript("jQuery(\"#icon-url\").removeClass(\"hide\")");`

然后直接sendkeys将文件路径传给该控件

`WebElement uploadButton = board1Window.findElement(By.name("image")); `

`String file="C:\\Users\\Public\\Pictures\\Sample Pictures\\flower.jpg";`

` uploadButton.sendKeys(file);  `

文件上传成功！