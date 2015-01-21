Centos 6.x 自带的 python 版本为 2.6.x，目前 python 主线版本为 2.7。
由于 yum 等工具依赖于 python 2.6，所以，如果不注意这些依赖关系的话，升级到 python 2.7 将导致 yum 工具包不能使用。
安装必需的开发包    
`yum groupinstall -y development`
或    
`yum groupinstall -y 'development tools'`

安装附加的软件包    
`yum install -y zlib-dev openssl-devel sqlite-devel bzip2-devel`

下载 python 源码    
`wget https://www.python.org/ftp/python/2.7.9/Python-2.7.9.tar.xz`    
解压    
`xz -d Python-2.7.9.tar.xz`    
`tar cfv Python-2.7.9.tar`

生成配置文件
默认文件安装在 /usr/local.    
`./configure --prefix=/usr/local`    
编译和安装    
`make && make altinstall`    
安装 pip   
`wget https://bootstrap.pypa.io/get-pip.py`    
`python2.7 get-pip.py`    

安装 virtualenv    
`pip install virtualenv`    

本文参考：    
https://pip.pypa.io/en/latest/installing.html
https://www.digitalocean.com/community/tutorials/how-to-set-up-python-2-7-6-and-3-3-3-on-centos-6-4