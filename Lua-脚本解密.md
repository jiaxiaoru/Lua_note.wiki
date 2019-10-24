教程：

[一个Lua脚本的解密过程](https://blog.csdn.net/qq_41995976/article/details/86495723)

[lua脚本的加密和解密(GG游戏脚本)](https://blog.csdn.net/clover_cc/article/details/80263196)

下载地址:

[unluac_2015_06_13.jar](https://zh.osdn.net/projects/sfnet_unluac/downloads/Unstable/unluac_2015_06_13.jar/)

[JDK](https://www.oracle.com/technetwork/java/javase/downloads/index.html)

[Visual Studio for Mac](https://visualstudio.microsoft.com/zh-hans/vs/mac/?rr=https%3A%2F%2Fwww.baidu.com%2Flink%3Furl%3DhqldgmIlUQsjgjSaJYusJFcQOXLUeZAqaXq-Ijcnk8xtJGMbT93mQfd_mZtN9cfVN3KUJ2ejU9D_6gmVQSR1iK%26wd%3D%26eqid%3Dc2a8023800021548000000065db11670)

安装完这三个工具后，新建一个文件夹放jar包和解密后的文件，把unluac_2015_06_13.jar丢进去，
￼￼￼￼![decryption_path](decryption_path.png)


终端cd进这个文件夹下如下命令，就可以了
￼![decryption_cmd](decryption_cmd.png)


这里简单点分解一下这个命令就是
java -jar unluac_2015_06_13.jar --rawstring 这是你要解密的脚本 > 这是你解密后的脚本(这个文本可以没有,没有的话他会帮你创建一个

解密成功