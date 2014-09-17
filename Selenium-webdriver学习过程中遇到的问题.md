### **Selenium webdriver学习过程中遇到的问题**

**1、上传图片，上传文件，selenium不能处理windows窗口，一直不能上传成功**

**解决办法：** selenium不能处理windows窗口，它能提供的方法就是，把图片或者文件的地址用sendkeys传给【上传文件/图片】控件。然而很多网页里面，程序员都把【上传文件/图片】的控件都写成隐藏的，然后写一些好看的或者需求要求的样式来实现控件的功能。解决这个问题，就得先把隐藏的空间写成可视的。用以下代码实现。

`JavascriptExecutor j= (JavascriptExecutor)driver;`

`j.executeScript("document.getElementById(\"icon-url\").style.opacity=\"1\";");`

`j.executeScript("jQuery(\"#icon-url\").removeClass(\"hide\")");`

然后直接sendkeys将文件路径传给该控件

`WebElement uploadButton = board1Window.findElement(By.name("image")); `

`String file="C:\\Users\\Public\\Pictures\\Sample Pictures\\flower.jpg";`

` uploadButton.sendKeys(file);  `

文件上传成功！

**2、打开火狐浏览器操作时，弹出更新框，没想想，就点了更新，然后再运行脚本，就开始报错，如下**

`org.openqa.selenium.firefox.NotConnectedException: Unable to connect to host 127.0.0.1 on port 7055 after 45000 ms. Firefox console output:l\\Temp\\anonymous2906916879776008860webdriver-`

**解决办法：**其实是因为浏览器更新了，但是之前用的selenium包跟不上，需要更新selenium包，然后我就去官网看了一下，确实最近selenium包相关火狐浏览器的更新做了相应的更新，然后下载下来，在脚本属性里面相应的将包替换一下就好了

**3、刚开始使用IE浏览器时，运行脚本，报错，如下**

`The path to the driver executable must be set by the webdriver.ie.driver system property; for more information, see http://code.google.com/p/selenium/wiki/InternetExplorerDriver. The latest version can be downloaded from http://selenium-release.storage.googleapis.com/index.html`

**解决办法：** 使用IE浏览器，需要配置IE的环境，在官网上下载一个IEDriverServer.exe，并用如下的代码进行设置。

`System.setProperty("webdriver.ie.driver","D:\\selenium\\IEDriverServer.exe");`

**4、如果IE浏览器设置安全性较高，在“Internet Options”中都不要选择“Enable Protected Mode”（保护模式），否则可能遇到如下的错误提示。**

`Exception in thread "main" org.openqa.selenium.remote.SessionNotFoundException: Unexpected error launching Internet Explorer. Protected Mode settings are not the same for all zones. Enable Protected Mode must be set to the same value (enabled or disabled) for all zones. (WARNING: The server did not provide any stacktrace information)`

**解决办法：**  解决方法网上有两种，一种是修改掉IE的设置，不要在任何情况下使用保护模式（protected mode），另一种即是前面代码中如下片段在运行时设置IE的Capabilities。

`import org.openqa.selenium.remote.DesiredCapabilities;`

`DesiredCapabilities ieCapabilities = DesiredCapabilities.internetExplorer();`

`ieCapabilities.setCapability(InternetExplorerDriver.INTRODUCE_FLAKINESS_BY_IGNORING_SECURITY_DOMAINS,true);`

`WebDriver driver = new InternetExplorerDriver(ieCapabilities);`

第一种方法，我的浏览器，没用。我用第二种解决了问题。详细可参考：http://smilejay.com/2012/09/selenium-webdriver-with-ie/

**5、iframe问题处理**

问题：有时候我们在定位一个页面元素的时候发现一直定位不了，反复检查自己写的定位器没有任何问题，代码也没有任何问题。这时你就要看一下这个页面元素是 否在一个iframe中，这可能就是找不到的原因之一。如果你在一个default content中查找一个在iframe中的元素，那肯定是找不到的。反之你在一个iframe中查找另一个iframe元素或default content中的元素，那必然也定位不到。

**解决办法：**先通过switch进入到iframe中，找到想找的元素，然后跳出来，进行其他的操作，如以下代码：
`WebElement aiframe = driver.findElement(By.tagName("iframe"));`//定位iframe元素

`driver.switchTo().frame(aiframe);`//进入到iframe中

`WebElement content=driver.findElement(By.className("CSS1Compat"));`//在iframe中定位要找的元素

`content.sendKeys("cke_contents_content");`//操作元素
	
`driver.switchTo().defaultContent();`//跳出iframe，不跳出来是不能进行iframe外的操作的