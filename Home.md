# Python第三方库安装和卸载
![](https://github.com/Hunter9418/picture.io/blob/master/codephoto/001.png)
Python是一门简洁、优雅的语言，丰富的第三方库能让我们很多的编程任务变得更加简单。对于想要用Python进行数据分析，就需要强大的Python第三库如numpy、pandas、matplotlib、scipy必不可少，而Python本身除标准库外都需要另行安装，安装这些第三方库（包）成为许多人的问题，下面我们以安装requests包为实例来看如何安装这些包，如果需要安装其他包，请把requests替换为想要安装的包名即可。
## 安装第三方库
虽然Python安装库的方式非常简单，但是由于不同环境经常会出现错误，所以这里尽可能提供多种安装方式避免无法安装的情况。
**注意：以下所有命令都是在Dos下进行，不是在编辑器环境下，如果提示‘pip’不是内部或外部命令，也不是可运行的程序请检查Python是否设置好环境变量。**
可参考[Python环境搭建及IDE选择](https://www.jianshu.com/p/0bd0bc73eff2)进行配置。
![](https://github.com/Hunter9418/picture.io/blob/master/codephoto/002.png)
## 方法一：包管理器（推荐）
Python有个专门管理第三方库的网站[PyPI](https://pypi.org/)。跟很多的编程语言一样，Python也有包管理器，通过包管理器我们能很方便安装或者卸载第三方库。使用pip或easy_install安装包会自动搜索pypi上最新的包，自动下载安装。如果安装其他的库，只需要将requests换成其他名字即可

`pip install requests`
`easy_install requests`

![](https://github.com/Hunter9418/picture.io/blob/master/codephoto/003.png)

## 方法二：源码安装
Python的很多第三方库都是开源的，我们能从[GitHub](https://github.com/)或者[PyPi](https://pypi.org/)下载到源码，大多数情况得到的源码都是`.zip tar.gz tar.zip tar.bz2`格式的压缩包。解压这些包，进入文件夹可以看到`setup.py`的文件，Windows下用Dos命令进行安装。这里以requests包为例，先到PyPi下载好`requests-2.9.1.tar.gz`这里解压到D盘跟目录后进入文件夹找到`setup.py`，然后按住Shift后再点击右键进入该文件夹的Dos命令窗口后输入以下的命令安装即可。

`python setup.py install`

![](https://github.com/Hunter9418/picture.io/blob/master/codephoto/004.png)

![](https://github.com/Hunter9418/picture.io/blob/master/codephoto/005.png)

![](https://github.com/Hunter9418/picture.io/blob/master/codephoto/006.png)
## 方法三：Anaconda安装

前面讲过Anaconda集成很多科学计算包，对于利用Python来说数据分析十分方便，可以省去很多安装时间，当然Anaconda也提供了类似pip的安装方式，区别的是Anaconda是在自己的网站所有相关的库，经常会有一些找不到包而安装失败的情况。安装方法跟pip一样都是在Dos命令下进行，这里就不再进行重复。

`conda install requests`

## 方法四：Pycharm安装

如果你已经安装好Pycharm，那么可以利用Available Packages的安装包，这种方式有时候会因为网络问题而安装失败，只需要换个网络环境多安装几次即可。


![](https://github.com/Hunter9418/picture.io/blob/master/codephoto/007.png)

![](https://github.com/Hunter9418/picture.io/blob/master/codephoto/008.png)

## 方法五：whl文件安装

除了下载源码安装外，我们还能利用whl文件进行库的安装，进入http://www.lfd.uci.edu/~gohlke/pythonlibs/后找到对应的Python版本和系统版本的whl文件下载到本地，这里我们存到D盘的根目录。一般py2.py3代表Python 2和3均可安装，而cp35则代表只能适用于Python 3.5，另外win32和amd64代表32位和64位系统的版本。

`pip install D:/requests-2.9.1-py2.py3-none-any.whl`


![](https://github.com/Hunter9418/picture.io/blob/master/codephoto/009.png)

![](https://github.com/Hunter9418/picture.io/blob/master/codephoto/010.png)

## 卸载第三方库

同样的卸载第三方库可以使用pip进行操作，输入下面命令后询问是否开始输入y后回车自动卸载完成。

`pip uninstall requests`


![](https://github.com/Hunter9418/picture.io/blob/master/codephoto/011.png)

## 查看装好的库

查看已经装好的库列表，库名后面带着版本号，也可以在编辑器环境下使用import requests导入相应的库，如果没有报错则说明导入成功。

`pip list`

![](https://github.com/Hunter9418/picture.io/blob/master/codephoto/012.png)

## 更换pip镜像源

PyPi地址在国外，因为有墙的原因所以有些地区使用pip安装第三方库的时候会出现下载慢甚至严重的无法访问导致安装失败。通过更换pip镜像源为国内地址可以解决上述问题。这里使用豆瓣的镜像源做演示，其他的镜像源可参考https://www.pypi-mirrors.org/ 给出的列表。
