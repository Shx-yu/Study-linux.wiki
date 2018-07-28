## 第六章shell

http:#www.runoob.com/linux/linux-shell.html

https:#learnxinyminutes.com/docs/powershell/

#!/bin/bash		#文件开头指定bash

运行:

	./xxx.sh

变量: 

	your_name="111"		#变量名

	readonly your_name	#只读

	unset your_name		#设置无效

	str='this is a string'	#字符串变量(原样输出)

	str="Hello,\"$your_name\"! \n"	#可以输出变量$your_name,\转义字符

	str2="hello,${your_name}"	#双拼接字符

	${#str}				#获取字符串长度

	`expr index "$string" l`	#查找字符串位置，输出3

	array=(value0 value1)		#数组

	valuen=${array[n]}		#读取数组，(下标)

	length=${#array_name[@]}	# 取得数组元素的个数

	# 或者

	length=${#array_name[*]}

	lengthn=${#array_name[n]}	# 取得数组单个元素的长度

	:<<EOF

	EOF				#转义字符	

	$#	传递到脚本的参数个数

	$*	以一个单字符串显示所有向脚本传递的参数。

	如"$*"用「"」括起来的情况、以"$1 $2 ⋯ $n"的形式输出所有参数。

	$$	脚本运行的当前进程ID号

	$!	后台运行的最后一个进程的ID号

	$@	与$*相同，但是使用时加引号，并在引号中返回每个参数。

	如"$@"用「"」括起来的情况、以"$1" "$2" ⋯ "$n" 的形式输出所有参数。

	$-	显示Shell使用的当前选项，与set命令功能相同。

	$?	显示最后命令的退出状态。0表示没有错误，其他任何值表明有错误。	


	command > file	将输出重定向到 file。

	command < file	将输入重定向到 file。

	command >> file	将输出以追加的方式重定向到 file。

	n > file	将文件描述符为 n 的文件重定向到 file。

	n >> file	将文件描述符为 n 的文件以追加的方式重定向到 file。

	n >& m	将输出文件 m 和 n 合并。

	n <& m	将输入文件 m 和 n 合并。

	<< tag	将开始标记 tag 和结束标记 tag 之间的内容作为输入。

