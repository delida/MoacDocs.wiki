#### 启动MOAC的Console常用两种方式：
* 通过本地IPC连接

	```
	./moac attach /xx/xxx/xxxx.ipc
	```
* 通过HTTP的RPC连接

	```
	./moac attach http://xxx.xxx.xxx.xxx:xxxx
	```
#### 常用功能如下：
* 通过相对路径装载并运行javascript文件

	```
	loadScript("mctest.js")
```

* 查看当前所有帐户的余额(依赖上一个功能，loadScript("mctest.js")

	```
	checkBalance()
	```

* 创建帐户

	```
	personal.newAccount()
	```


