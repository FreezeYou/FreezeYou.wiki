###### 注：免ROOT目前已知在部分特定系统环境下难以成功启用，如 个别搭载YunOS系统的设备、部分搭载Funtouch OS系统的设备。
###### _[现已启用新的Wiki页→ ](https://wiki.playhi.net/index.php?title=%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94_For_%E7%94%A8%E6%88%B7_-_FreezeYou#.E5.85.8DROOT.E6.BF.80.E6.B4.BB)_  
## 发生什么啦？
### adb server version doesn't match this client（常见于Windows用户）
* 把解压后得到的adb文件，删去占用空间较大的那个（约2544KB），再试试？
### java.lang.IllegalStateException:（“正在尝试启用免ROOT模式……”）
* 请检查您系统设置中账户中的账户是否**全部删除**了（需要**全部**删除，免ROOT启用后，可以再手动加回去）（实在删不掉的账户，可以试试先备份相关的应用数据以后卸载相关应用，成功后再恢复备份），如果不清楚是哪个应用程序的账户没有清除干净，请在`“正在尝试启用免ROOT模式……”`上方，寻找`“当前设备账户信息：”`在`Accounts`组中，检查`type=`这一项，`=`后面的是应用程序包名，然后在 **_FreezeYou_** 中寻找该包名对应的程序即可获知账户来自哪个应用程序。


## 需要帮助
* 如还有疑问，可以 [加入QQ群(704086494)](https://shang.qq.com/wpa/qunwpa?idkey=1b94199f20fa607ca03d33a8b53f37203fbf721e84900a7e20d89ba5a6fd3da5) 或 前往`酷安FreezeYou!评论区` 或 至[论坛](https://forum.playhi.cf/forum.php?mod=forumdisplay&fid=58) 提问。