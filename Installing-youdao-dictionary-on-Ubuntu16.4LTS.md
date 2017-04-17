
***

我的环境是 Ubuntu 16.04 x64，从 http://cidian.youdao.com/index-linux.html 下载得到 Ubuntu 的 64位包：youdao-dict_1.1.0-0-ubuntu_amd64.deb，使用 dpkg -i 命令安装后修复依赖，但是发现安装不成功。

Google了一番，找到了这个帖子：http://www.time-track.cn/install-youdaodict-in-xenial.html  。

问题在于有道词典的软件包依赖于gstreamer0.10-plugins-ugly ，但是在 Ubuntu 16.04 中，已经去掉了 gstreamer0.10-plugins-ugly ，所以有道词典没法安装。 

但是实测发现即使没有 gstreamer0.10-plugins-ugly  ，也不影响有道词典的使用。  

所以我们可以去掉deb包里面对于 gstreamer0.10-plugins-ugly  的依赖。具体操作如下：  

**dpkg -X ./youdao-dict_1.1.0-0-ubuntu_amd64.deb  youdao**      #将 deb 包解压到 youdao 目录
**dpkg -e ./youdao-dict_1.1.0-0-ubuntu_amd64.deb youdao/DEBIAN**    #解压 deb 包中的 control 信息
vi youdao/DEBIAN/control      #编辑 control 文件，去掉 Depends 里的 gstreamer0.10-plugins-ugly 
**mkdir youdaobuild **     #创建 youdaobuild 目录
**dpkg-deb -b youdao youdaobuild/**    #重新打包

然后**dpkg -i**安装这个新的 deb 包，**sudo apt-get -f install**修复依赖即可。
