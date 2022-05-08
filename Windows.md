# Windows安装pyhanlp指南

pyhanlp完全兼容Windows，依然一句话安装：

```
pip install pyhanlp
```

如果安装失败，请根据报错排查：

## jpype1

pyhanlp目前使用jpype1这个Python包来调用HanLP，如果遇到：

```
building '_jpype' extension
error: Microsoft Visual C++ 14.0 is required. Get it with "Microsoft Visual
C++ Build Tools": http://landinghub.visualstudio.com/visual-cpp-build-tools
```

则推荐利用轻量级的Miniconda来下载编译好的jpype1。[Miniconda](https://conda.io/miniconda.html)是Python语言的开源发行版，提供更方便的包管理。安装时请勾选：

![conda](http://wx3.sinaimg.cn/large/006Fmjmcly1fq4s6z5kaaj30gl0dnq44.jpg)

然后执行：

```
conda install -c conda-forge openjdk python=3.8 jpype1=0.7.0 -y
pip install pyhanlp
```

## 自定义词典c:/program读取错误

请不要将Python安装到`c:/program files`，解决方案参考 https://github.com/hankcs/HanLP/issues/1025

## Java

未安装Java时会报错：

```
jpype._jvmfinder.JVMNotFoundException: No JVM shared library file (jvm.dll) foun
d. Try setting up the JAVA_HOME environment variable properly.
```

HanLP主项目采用Java开发，所以需要Java运行环境。

最简单保险的方法是利用conda安装：

```shell
conda install -c conda-forge openjdk python=3.8 jpype1=0.7.0 -y
```

自己安装的话，请下载[JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)。你需要保证JDK位数、操作系统位数和Python位数一致。pyhanlp在64位系统上通过了所有测试；在32位系统上可以运行但不做保证。你可能还需要设置`JAVA_HOME`环境变量，参考[教程](https://bbs.hankcs.com/t/hanlp-java/999)。

## cygwin

请注意cygwin内部的路径都是虚拟的，外部JVM访问不到。如果你遇到类似:

```
raise _RUNTIMEEXCEPTION.PYEXC("Class %s not found" % name)
jpype._jexception.RuntimeExceptionPyRaisable: java.lang.RuntimeException: Class 
com.hankcs.hanlp.dictionary.CustomDictionary not found
```

请不要`export HANLP_JAR_PATH=/usr/...`，JVM访问不到这个路径；你的路径应该是Windows路径`export HANLP_JAR_PATH=C:/...`。同理，`hanlp.properties`中的root也必须是Windows路径。

## 测试安装

执行`hanlp`命令来验证安装。其它子命令也完全支持：

![cmd](http://wx2.sinaimg.cn/large/006Fmjmcly1fq4t3hwho0j30l70b5abo.jpg)

如果发生了本页面没有收录的错误，请提交issue（注明报错信息、操作系统和Python版本），谢谢。

如果你仍然看不懂，也许[傻瓜虚拟机](https://od.hankcs.com/book/intro_nlp/%E5%82%BB%E7%93%9C%E8%99%9A%E6%8B%9F%E6%9C%BA/)更合适你？

