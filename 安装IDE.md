# ccs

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

# IAR

**IAR for ARM 8.3破解版(IAR Embedded Workbench for ARM)**是一款微处理器开发的一个**集成开发环境软件**，该集成开发环境中包含了IAR的C/C++编译器、 汇编工具、链接器、库管理器、文本编辑器、工程管理器和C-SPY调试器，支持ARM，AVR，MSP430等芯片内核平台，本次为大家带来了IAR for ARM 8.30 最新破解版的下载地址，并为大家附上了注册机和详细的安装激活图文教程，欢迎有需要此款工具的朋友们前来下载使用。

### 软件特别说明

我们需要两个程序，一个是IAR本体，我们可以通过``IAR System``的[这个](https://www.iar.com/iar-embedded-workbench/#!?architecture=MSP430)页面来下载，点击``Download a free trial!                     ``来下载。此外，我们还需要一个破解器[License+Generator.exe](https://github.com/ptrtonull-workshop/Ti/releases/download/tool/License+Generator.exe)。

### 安装激活教程

1、在本站下载并安装软件，安装完成后，如图所示，打开系统开始菜单中的：IAR License Manager for arm 8.22.1
![1.png](https://i.loli.net/2019/06/06/5cf923179e85393122.png)
2、会弹出如图所示的软件注册界面，选择第一项拥有许可证号码
![2.png](https://i.loli.net/2019/06/06/5cf9231722d1d69977.png)
3、在安装包中找到Keygen.rar注册机解压，如图所示，得到License Generator.exe注册生成工具，双击License Generator.exe运行

![3.png](https://i.loli.net/2019/06/06/5cf92316e6f9254771.png)选择no，点下一步

4、点击generate生成按钮，生成注册码1126-004-558-1612

![4.png](https://i.loli.net/2019/06/06/5cf923172e1a499479.png)

5、将生成的注册码复制到软件注册界面，选择断网，（我们整个激活是离线激活，所以一定要断网）点击下一步

![5.png](https://i.loli.net/2019/06/06/5cf92317600fd89811.png)

6、出现如下弹窗，点击是，选择离线激活

![6.png](https://i.loli.net/2019/06/06/5cf92316e530717036.png)

7、如图所示，继续选择第一项，离线激活，点下一步

![7.png](https://i.loli.net/2019/06/06/5cf9231720fcd96346.png)

8、该许可证是否应该锁定在硬件加密狗上，我们选择no，点下一步

![8.png](https://i.loli.net/2019/06/06/5cf923171f2da82959.png)

9、如图所示，浏览到桌面，选择到文件ActivationInfo.txt，然后点下一步

![9.png](https://i.loli.net/2019/06/06/5cf923174b95044984.png)

10、会在桌面生成一个ActivationInfo.txt文本，如图所示

![10.png](https://i.loli.net/2019/06/06/5cf92316d8c5035231.png)

11、回到注册机，点browse按钮选择已生成在桌面的ActivationInfo.txt文件：C:\\Users\\dpg\\Desktop\\ActivationInfo.txt，

![11.png](https://i.loli.net/2019/06/06/5cf9233a56c2016806.png)

12、再点Activate license，生成破解文件ActivationResponse.txt

![12.png](https://i.loli.net/2019/06/06/5cf9233a1a5d623996.png)

13、回到软件注册界面，点下一步

![13.png](https://i.loli.net/2019/06/06/5cf9233a2177e58550.png)

14、浏览到刚生成的机会文件ActivationResponse.txt，点下一步

![14.png](https://i.loli.net/2019/06/06/5cf9233a23d5097888.png)

15、以上操作完成后，软件已经完美破解l

![15.png](https://i.loli.net/2019/06/06/5cf9233a1edb615298.png)

16、运行快捷方式IAR Embedded Workbench.exe,默认英文，点ok

![16.png](https://i.loli.net/2019/06/06/5cf9233a1c46935396.png)

17、软件正常运行，所有功能都可以免费使用了

---------------------------------------------------


原网址: [访问](https://www.jb51.net/softs/605110.html#downintro2)

创建于: 2019-06-06 22:10:20