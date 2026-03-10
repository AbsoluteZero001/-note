# Gobuster 目录爆破学习笔记


一：环境准备
![alt text](image.png)
使用gobuster -h指令查看版本


##


二：确认目标网站是否可访问
![alt text](image-1.png)
使用curl http://testphp.vulnweb.com指令确认网站目标访问
如果返回 HTML 页面说明网站正常。


##


三：初步信息收集
例如：http://testphp.vulnweb.com

![alt text](image-2.png)

首页通常能看到：
/login.php
/artists.php
/listproducts.php
但是很多网站会隐藏后台，这些就需要目录爆破。

##

四：选择爆破字典

![alt text](image-3.png)

ls /usr/share/wordlists/dirb/
常用字典：common.txt
路径：/usr/share/wordlists/dirb/common.txt

##

五：第一次基础目录爆破

![alt text](image-4.png)

执行：gobuster dir -u http://testphp.vulnweb.com -w /usr/share/wordlists/dirb/common.txt
参数：

- dir = 目录爆破模式
  -u = 目标网站
  -w = 字典
- 运行后结果示例：
- 
  ![alt text](image-5.png)
  
- /admin (Status: 301)
  /images (Status: 301)
  /css (Status: 301)
  /secured (Status: 401)
- | 状态码 | 含义           |
  | ------ | -------------- |
  | 200    | 页面存在       |
  | 301    | 目录存在       |
  | 403    | 存在但禁止访问 |
  | 401    | 需要认证       |

##

六：增加线程加速
由于默认目录爆破速度较慢
使用-t 参数提升多线程并发

![alt text](image-6.png)

使用：gobuster dir \
-u http://testphp.vulnweb.com \
-w /usr/share/wordlists/dirb/common.txt \
-t 50

- 参数：
  -t 50
  表示：
  50线程并发
-

##

七：爆破隐藏文件
很多网站存在：
php，html，txt，bak，zip

![alt text](image-7.png)

gobuster dir \
-u http://testphp.vulnweb.com \
-w /usr/share/wordlists/dirb/common.txt \
-x php,html,txt,bak
-t 100

| 参数 | 作用                   |
| ---- | ---------------------- |
| -x   | 指定要扫描的文件扩展名 |


![alt text](image-8.png)

扫描结果示例：
/index.php (Status: 200)
/404.php (Status: 200)
/crossdomain.xml (Status: 200)

##

八：分析扫描结果
扫描完成后，需要对返回的路径进行分析，重点关注 HTTP 状态码。

例如扫描结果：

#

/admin (Status: 301)
/artists.php (Status: 200)
/login.php (Status: 200)
/index.bak (Status: 200)
/cgi-bin (Status: 403)
/secured (Status: 301)

#

状态码重点含义
状态码 含义

#

200 页面真实存在
301 目录存在并跳转
302 页面重定向
403 目录存在但禁止访问
401 需要身份认证

#

重点关注目录

#

/admin
/secured
/cgi-bin
/index.bak
/CVS

#

这些目录通常可能存在：
后台系统
服务器脚本
源码文件
配置文件

##

九：访问发现的目录

![alt text](image-9.png)

http://testphp.vulnweb.com/index.bak
可能是网站 备份文件泄露。

##

十：对发现目录进行二次扫描
如果发现新的目录，需要继续进行 深度扫描。

![alt text](image-10.png)

结果：
Progress: 4613 / 4613 (100.00%)
Finished
这说明：
admin 目录下没有 common.txt 字典里的路径
换句话说：
没有发现新的目录或文件

##

十一：使用更大的字典进行深度扫描
有时候 common.txt 字典太小，可能扫描不到隐藏目录，因此需要使用更大的字典。、
查看系统中的字典：
ls /usr/share/wordlists/

![alt text](image-11.png)

dirbuster（更大的字典）
路径：
/usr/share/wordlists/dirbuster/

![alt text](image-12.png)

查看：
ls /usr/share/wordlists/dirbuster
推荐使用：

directory-list-2.3-medium.txt

原因：

包含约 220000 个路径词条
可以发现更多隐藏目录

字典路径：
![alt text](image-13.png)

/usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
十三：进行深度目录爆破

![alt text](image-14.png)


##

十四：保存扫描结果
为了方便后续分析，可以将扫描结果保存到文件。

![alt text](image-15.png)


##

十五：实验报告标准结论
通过 Gobuster 工具对 http://testphp.vulnweb.com 进行目录爆破，
使用 common.txt 字典和 directory-list-2.3-medium.txt 深度扫描，
成功发现多个隐藏目录与文件，包括 admin、secured、login.php 等。
通过访问 index.bak 发现可能存在网站备份文件泄露风险。
