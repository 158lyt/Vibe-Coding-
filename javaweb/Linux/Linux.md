# Linux

## 基础

### 操作系统

#### 桌面操作系统

Windows	用户数量最多
MacOS	操作体验好，办公人士首选
Linux	用户数量少(桌面操作系统,Linux使用较少)

#### 服务器操作系统

Unix	安全、稳定、付费
Linux	安全、稳定、免费、占有率高
Windows Server	付费、占有率低

#### 移动设备操作系统

- Android	基于 Linux 、开源，主要用于智能手机、平板电脑和智能电视
- IOS	苹果公司开发、不开源，用于苹果公司的产品，例如：iPhone、 iPad
- HarmonyOS	华为公司开发、开源，目前用于华为公司的产品

### Linux系统版本

1. 内核版
- 由Linus Torvalds及其团队开发、维护
- 免费、开源
- 负责控制硬件
2. 发行版
- 基于Linux内核版进行扩展
- 由各个Linux厂商开发、维护
- 有收费版本和免费版本
![alt text](image.png)
### 虚拟机
虚拟机（Virtual Machine）指通过软件模拟的具有完整硬件系统功能、运行在完全隔离环境中的完整计算机系统。常用虚拟机软件： 
- VMWare 
- VirtualBox
- VMLite WorkStation
- Qemu
- HopeddotVOS

#### 目录结构
登录到Linux系统之后，我们需要先来熟悉一下Linux的目录结构。在Linux系统中，也是存在目录的概念的，但是Linux的目录结构和Windows的目录结构是存在比较多的差异的 在Windows目录下，是一个一个的盘符(C盘、D盘、E盘)，目录是归属于某一个盘符的。Linux系统中的目录有以下特点： 
-  / 是所有目录的顶点
- 目录结构像一颗倒挂的树
![alt text](image-1.png)
![alt text](image-3.png)
![alt text](image-2.png)

## Linux具体学习

### Linux常用命令
- Linux 命令格式：command [-options] [parameter]
- command：命令名
- [-options]：选项，可用来对命令进行控制，也可以省略 （可选）
- [parameter]：参数，可以是零个、一个或多个（可选）
**使用技巧：**
- Tab键自动补全
- 连续两次Tab键，给出操作提示
- 使用上下箭头快速调出曾经使用过的命令
- 使用clear命令或Ctrl+l快捷键实现清屏

#### 目录操作命令

**ls**
- 作用: 显示指定目录下的内容
- 语法: ```ls [-al] [dir]```
- 说明:
1. ```-a  --all ``` 显示所有文件，包括以 . 开头的隐藏文件
2. `-l  --long ` 使用长格式显示，包含权限、所有者、大小、修改时间等详细信息
3. `-p  --parents`  自动创建路径中缺失的父目录；如果目录已存在也不会报错
4. `-r --recursive ` 递归删除目录及其内部所有内容（默认 rm 不能直接删目录）
5. `-f  --force ` 强制删除，忽略不存在的文件，且不询问确认
- 注意:
由于我们使用ls命令时经常需要加入-l选项，所以Linux为 ```ls -l ```命令提供了一种简写方式，即 ```ll```   
- 常见用法:
    - ```ls -al```           查看当前目录的所有文件及目录详细信息
    - ```ls -al /etc ``` 查看/etc目录下所有文件及目录详细信息
    - ```ll`` 查看当前目录文件及目录的详细信息 
![alt text](image-4.png)
![alt text](image-5.png)
**注：**
- 在类 Unix 系统（如 Linux、macOS）中，以 “.” 开头的文件或目录被默认为隐藏文件
- ll是ls -l的缩写
- . 代表当前目录   .. 代表上一级目录

#### cd
- 作用: 用于切换当前工作目录，即进入指定目录
- 语法:` cd [dirName]`
        
- 特殊说明:
       ` ~ `       表示用户的home目录
       ` .   `      表示目前所在的目录
       ` ..  `      表示目前目录位置的上级目录
- 备注: 
       用户的home目录 
       root用户        /root
       其他用户        /home/xxx

#### mkdir

- 作用: 创建目录
- 语法: mkdir [-p] dirName
- 说明:
        -p: 确保目录名称存在，不存在的就创建一个。通过此选项，可以实现多层目录同时创建
- 举例:
    mkdir itcast  在当前目录下，建立一个名为itcast的子目录
    mkdir -p itcast/test   在工作目录下的itcast目录中建立一个名为test的子目录，若itcast目录不存在，则建立一个

`-p`参数代表如果父目录不存在，则创建父目录
#### rm
- 作用: 删除文件或者目录
- 语法: rm [-rf] name
- 说明:
    -r: 将目录及目录中所有文件（目录）逐一删除，即递归删除
    -f: 无需确认，直接删除 
- 举例:
    ` rm -r itcast/ `   删除名为itcast的目录和目录中所有文件，删除前需确认
    ` rm -rf itcast/ `   无需确认，直接删除名为itcast的目录和目录中所有文件
    ` rm -f hello.txt `  无需确认，直接删除hello.txt文件

**注意：**
对于删除的指令，执行时务必慎重，确认无误

### 文件操作
#### 文件查看
**cat**
- 作用: **用于显示文件内容**
- 语法: cat [-n] fileName
- 说明:
        -n: 由1开始对所有输出的行数编号
- 举例:
        cat /etc/profile                查看/etc目录下的profile文件内容
**more**
- 作用: **以分页的形式显示文件内容**
- 语法: more fileName
- 操作说明:
  - 回车键               向下滚动一行
  - 空格键               向下滚动一屏
  - b                       返回上一屏
  - q或者Ctrl+C        退出more 
- 举例：
  - more /etc/profile                以分页方式显示/etc目录下的profile文件内容
**head**
- 作用：**查看文件开头的内容**
- 语法：head [-n] fileName
- 说明:
  - -n ：输出文件开头的n行内容
- 举例：
  - head 1.log  默认显示1.log文件开头的10行内容
  - head -20 1.log  显示1.log文件开头的20行内容
- 默认是十行，用-20改变行数，后面加文件开头
**tail**
- 作用: **查看文件末尾的内容**
- 语法: tail [-f] fileName
- 说明:
        -f : 动态读取文件末尾内容并显示，通常用于日志文件的内容输出   
- 举例: 
  - tail /etc/profile                显示/etc目录下的profile文件末尾10行的内容
  - tail -20 /etc/profile           显示/etc目录下的profile文件末尾20行的内容
  - tail -f /itcast/my.log          动态读取/itcast目录下的my.log文件末尾内容并显示

**cp**复制（+粘贴）
- 作用: 用于复制文件或目录
- 语法: cp [-r] source dest
- 说明:
-r: 如果复制的是目录需要使用此选项，此时将复制该目录下所有的子目录和文件
- 举例:
cp hello.txt itcast/            将hello.txt复制到itcast目录中
cp hello.txt ./hi.txt           将hello.txt复制到当前目录，并改名为hi.txt
cp -r itcast/ ./itheima/            将itcast目录和目录下所有文件复制到itheima目录下
cp -r itcast/* ./itheima/                  将itcast目录下所有文件复制到itheima目录下

**mv**剪切
- 作用: 为文件或目录**改名**、或**将文件或目录移动到其它位置**
- 语法: mv source dest
- 举例:
  - mv hello.txt hi.txt                   将hello.txt改名为hi.txt
  - mv hi.txt itheima/                   将文件hi.txt移动到itheima目录中
  - mv hi.txt itheima/hello.txt        将hi.txt移动到itheima目录中，并改名为hello.txt
  - mv itcast/ itheima/                 如果itheima目录不存在，将itcast目录改名为itheima
  - mv itcast/ itheima/                 如果itheima目录存在，将itcast目录移动到itheima目录中

mv 原来文件名 改后文件名 改名
mv 原文件名 目标目录 移位置
mv 文件名 目标地址 移位置+改名

**tar**
- 作用: **对文件进行打包、解包、压缩、解压**
- 语法: **tar  [-zcxvf]  fileName  [files]**
    包文件后缀为.tar表示只是完成了打包，并没有压缩
    包文件后缀为.tar.gz表示打包的同时还进行了压缩
- 说明:
  - -z: z代表的是gzip，通过gzip命令处理文件，gzip可以对文件压缩或者解压
  - -c: c代表的是create，即创建新的包文件
  - -x: x代表的是extract，实现从包文件中还原文件
  - -v: v代表的是verbose，显示命令的执行过程
  - -f: f代表的是file，用于指定包文件的名称
- 举例：
  - 打包
    - tar -cvf hello.tar ./*                                  将当前目录下所有文件打包，打包后的文件名为hello.tar
    - tar -zcvf hello.tar.gz ./*                          将当前目录下所有文件打包并压缩，打包后的文件名为hello.tar.gz
  - 解包
    - tar -xvf hello.tar                                          将hello.tar文件进行解包，并将解包后的文件放在当前目录
    - tar -zxvf hello.tar.gz                                  将hello.tar.gz文件进行解压，并将解压后的文件放在当前目录
    - tar -zxvf hello.tar.gz -C /usr/local     将hello.tar.gz文件进行解压，并将解压后的文件放在/usr/local目录

**vi / vim**
- 作用: vi命令是Linux系统提供的一个文本编辑工具，可以对文件内容进行编辑，类似于Windows中的记事本
- 语法: vi fileName
- 说明:
  - 1). vim是从vi发展来的一个功能更加强大的文本编辑工具，编辑文件时可以对文本内容进行着色，方便我们对文件进行编辑处理，所以实际工作中vim更加常用。
  - 2). 要使用vim命令，需要我们自己完成安装。可以使用下面的命令来完成安装：**yum install vim**
- 三种模式:
  - 命令模式
    - A. 命令模式下可以查看文件内容、移动光标（上下左右箭头、gg、G)
    - B. 通过vim命令打开文件后，默认进入命令模式
    - C. 另外两种模式需要首先进入命令模式，才能进入彼此
命令模式指令
含义
gg
定位到文本内容的第一行
G
定位到文本内容的最后一行
dd
删除光标所在行的数据
ndd
删除当前光标所在行及之后的n行数据
u
撤销操作
i 或 a 或 o 
进入插入模式(进入后光标所处的位置不同而已)
  - 插入模式
    - A. 插入模式下可以对文件内容进行编辑
    - B. 在命令模式下按下[i,a,o]任意一个，可以进入插入模式。进入插入模式后，下方会出现【insert】字样
    - C. 在插入模式下按下ESC键，回到命令模式
    
  - 底行模式
    - A. 底行模式下可以通过命令对文件内容进行查找、显示行号、退出等操作
    - B. 在命令模式下按下[:,/]任意一个，可以进入底行模式
    - C. 通过/方式进入底行模式后，可以对文件内容进行查找
    - D. 通过:方式进入底行模式后，可以输入wq（保存并退出）、q!（不保存退出）、set nu（显示行号）
底行模式指令
含义
:wq
保存并退出
:q!
不保存退出
:set nu
显示行号
:set nonu
取消行号显示
:n
定位到第n行，如 :10 就是定位到第10行
2.7.2 grep
- 作用: 从指定文件中查找指定的文本内容
- 语法: grep word fileName
- 选项：
  - -i: 检索的关键字忽略(ignore)大小写
  - -n: 显示关键字所在的这一行的行号
  - -A: 输出关键字所在行及之后(After)的几行记录 (如:-A5 表示输出关键字所在行之后的5行记录)
  - -B: 输出关键字所在行及之前(Before)的几行记录 (如:-B5 表示输出关键字所在行之前的5行记录)
- 举例:
  - grep Hello HelloWorld.java        查找HelloWorld.java文件中出现的Hello字符串的位置
  - grep hello *.java                        查找当前目录中所有.java结尾的文件中包含hello字符串的位置