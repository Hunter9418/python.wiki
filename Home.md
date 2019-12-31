# Python第三方库安装和卸载
![](https://note.youdao.com/yws/api/personal/file/66294A284E5D4290BC9524515C60F9C9?method=download&shareKey=2ac22444598f8c3eda2c87705881b0ff)

![ijiangtao](https://ipictures.github.io/me/phonephoto/ijiangtao201902172323.jpg)
Python是一门简洁、优雅的语言，丰富的第三方库能让我们很多的编程任务变得更加简单。对于想要用Python进行数据分析，就需要强大的Python第三库如numpy、pandas、matplotlib、scipy必不可少，而Python本身除标准库外都需要另行安装，安装这些第三方库（包）成为许多人的问题，下面我们以安装requests包为实例来看如何安装这些包，如果需要安装其他包，请把requests替换为想要安装的包名即可。
## 安装第三方库
虽然Python安装库的方式非常简单，但是由于不同环境经常会出现错误，所以这里尽可能提供多种安装方式避免无法安装的情况。
**注意：以下所有命令都是在Dos下进行，不是在编辑器环境下，如果提示‘pip’不是内部或外部命令，也不是可运行的程序请检查Python是否设置好环境变量。**
可参考[Python环境搭建及IDE选择](https://www.jianshu.com/p/0bd0bc73eff2)进行配置。
![](https://upload-images.jianshu.io/upload_images/1428402-82a6f5ce322279bf.png)
## 方法一：包管理器（推荐）
Python有个专门管理第三方库的网站[PyPI](https://pypi.org/)。跟很多的编程语言一样，Python也有包管理器，通过包管理器我们能很方便安装或者卸载第三方库。使用pip或easy_install安装包会自动搜索pypi上最新的包，自动下载安装。如果安装其他的库，只需要将requests换成其他名字即可
`pip install requests`