## 第三章目录管理

文件基本属性(ls -l):

	ls -al test1 查看test1的权限。

	文件分4块:

![文件管理](images/file.png)


	1.d表示目录(-文件、|链接文件、b存储接口设备、c键盘鼠标等)

	2.属主权限(owner)

	3.属组权限(group)

	4.其他用户权限(others)

	*r(read)=4,w(write)=2,x(execute)=1*

	chomd 775(rwx-rwx-rx)

命令查询:

	chgrp [-R] 属组名 文件名      更改文件属组		

	chown [-R] 属主名 属组名 文件名更改文件属主，同时更改文件属组     

	chmod [-R] xyz 文件或目录

	pwd 是Print Working Directory的缩写，就是目前所在目录的命令

	mv  移动文件，改文件名

文件内容查看:

	cat/tac	从头/尾 开始显示

	nl   带行号输出

	more 一页页显示，

	less 同more，可以往前翻页

	head 看头几行

	tail 看后几行

