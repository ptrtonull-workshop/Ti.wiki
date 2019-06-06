
我们选择CCS(Code Composer Studio)作为MSP430系列芯片的集成开发环境。

### 下载安装包

我们这里选择下载Off-line Installers版的CCS，首先，打开ti官网的这个[页面](http://software-dl.ti.com/ccs/esd/documents/ccs_downloads.html)：

![6.png](https://i.loli.net/2019/06/06/5cf901a2433d466435.png)

我们选择最新版的Windows版本下载，由于是离线版，不需要多余的下载，大小达到了800m+，下载完毕之后，我们得到一个压缩包，我们将这个压缩包解压到windows系统一个盘根目录下，你也可以在根目录创立一个叫ti的文件夹然后把文件丢进去：

![7.png](https://i.loli.net/2019/06/06/5cf902793a1ab46654.png)

我们执行``ccs_setup_win64_9.0.1.00004.exe``这个文件进入安装环节：

我们首先同意一个协定：

![1.png](https://i.loli.net/2019/06/06/5cf90311ed1ab82617.png)

由于我们用的是MSP430的芯片，我们选择安装``MSP430 ultra-low power MCUs``这个选项安装MSP450相关的文件

![3.png](https://i.loli.net/2019/06/06/5cf90311e9d9648491.png)

这应该是更细节的选择，但只有一项，就直接选呗

![4.png](https://i.loli.net/2019/06/06/5cf90311dfcb765179.png)

选择安装路径，默认的就行，只要路径没有中文进行，注意也不要安装在``Program Files``文件夹里，软件说这样就不能接收到软件的更新了

![2.png](https://i.loli.net/2019/06/06/5cf90311bd4e594036.png)

等待安装，等着就行，不需要什么操作

![5.png](https://i.loli.net/2019/06/06/5cf90311e791089384.png)

安装完毕：

![8.png](https://i.loli.net/2019/06/06/5cf904b7db5ab22002.png)
### 启动
我第一次启动的时候CCS会闪退，后来查询了一下，发现CCS不仅要安装在英文目录下、使用英文路径的仓库，还要求用户的系统账号是英文的，这
就比较麻烦了，我采用这个博客里的方法进行[更换](https://blog.csdn.net/qq_36303862/article/details/85132285)，实测是可以的，
但是注销了原有的账户，使用新的账户之后，按下Windows键没办法弹出面板，搜索也不管用了，我也不知道什么原因。
