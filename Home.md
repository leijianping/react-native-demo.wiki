
react-native 环境安装

一、下载安装软件 
1、android-studio-ide-181.5014246-windows.exe 网址：http://www.android-studio.org/
2、SDK tool 网址：http://www.android-studio.org/下载需要用的安卓版本 
3、第三方虚拟设备Genymotion 
4.JDK 1.8以上 
5.pyhton2.7 
6.node npm 安装最新版，如果更新node版本需要注意安装路径和更新路径不一致问题，需要修改环境变量。

2、安装步骤 
安装node环境：
npm config set registry https://registry.npm.taobao.org --global
npm config set disturl https://npm.taobao.org/dist --global
npm install -g  react-native-cli
安装JDK：
下载1.8
设置环境变量，具体百度

安装安卓环境：
安装android-studio
安装sdk tools
设置android-studio SDK路径 JDK路径
设置SDK环境变量 
下载安卓版本的api 我下的是9.0
安装设备虚拟机
创建虚拟接
创建安卓工程，选择虚拟机运行 如果虚拟机出现helloword则安卓环境安装成功
注意：不要使用官方的虚拟机问题很多，且很慢

安装python2.7
下载安装，设置环境变量

3、环境安装好之后开始创建工程
react-native init MyApp --version 0.44.3
cd AwesomeProject
react-native run-android
此时可能会出现很多问题
记录下遇到的问题：
1、Error: Unable to resolve module `./index` from `
解决办法：使用react-native start和另一个tab终端react-native run-android
2、node版本兼容性问题
更新到最新版本


