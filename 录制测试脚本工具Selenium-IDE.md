### 简要介绍
* Selenium IDE是通过监听用户对html页面的操作来录制脚本的,是真正能够监听用户对html页面的操作的录制工具。
* Selenium IDE可以生成7种语言的脚本：html,java,C#,ruby,python,perl,php。
* Selenium IDE是FireFox的一个插件。

### Selenium IDE安装
* 打开firefox浏览器，进入官网Http://seleniumhq.org/download/，找到selenium IDE的下载链接，firefox会有提示安装插件
* 注意：只适用于火狐浏览器

### Selenium IDE界面介绍
![IDE界面](https://raw.githubusercontent.com/zhaohuif/-/master/11.png)

1. 文件：创建、打开和保存测试案例和测试案例集。编辑：复制、粘贴、删除、撤销和选择测试案例中的所有命令。Options : 用于设置seleniunm IDE。

2. 用来填写被测网站的地址。

3. 速度控制：控制案例的运行速度。

4. 运行所有：运行一个测试案例集中的所有案例。

5. 运行：运行当前选定的测试案例。

6. 暂停/恢复：暂停和恢复测试案例执行。

7. 单步：可以运行一个案例中的一行命令。

8. 录制：点击之后，开始记录你对浏览器的操作。

9. 案例集列表。

10. 测试脚本；table标签：用表格形式展现命令及参数。source标签：用原始方式展现，默认是HTML语言格式，也可以用其他语言展示。

11. 查看脚本运行通过/失败的个数。

12. 当选中前命令对应参数。

13. 日志/参考/UI元素/Rollup

日志：当你运行测试时，错误和信息将会自定显示。

参考：当在表格中输入和编辑selenese命令时，面板中会显示对应的参考文档。

UI元素/Rollup:参考帮助菜单中的，UI-Element Documentation。

### Selenium IDE的使用

* 录制

   参考界面介绍8.点击录制按钮，浏览器的操作将会录制成脚本

* 调试脚本

设置断点
![设置断点](https://raw.githubusercontent.com/zhaohuif/-/master/QQ%E6%88%AA%E5%9B%BE20140910150349.png)

  要设置断点，先选择一行命令，点击鼠标右键，在下拉菜单中选择“Toggle Breakpoint”命令，点击“运行”按钮，脚本会运行到断点处停止。


   
  