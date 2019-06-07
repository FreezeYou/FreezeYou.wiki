###### 最新公开版本：[![GitHub release](https://img.shields.io/github/release/Playhi/FreezeYou.svg)](https://github.com/Playhi/FreezeYou/releases)
###### _[更新的 免ROOT激活流程](https://zidon.net/MRootUse.html)_
## 所需材料
* ADB工具（下方提供）
* 一些代码（下方提供）
* 系统版本不小于Android5.0且已安装FreezeYou的设备（自备）
## 资料下载
* [ADB工具与代码包（.zip格式）：](https://app.playhi.cf/freezeyou/attachment/urt.zip) **[下载地址1(源站)](https://app.playhi.cf/freezeyou/attachment/urt.zip)** | **[下载地址2(百度网盘)](https://pan.baidu.com/s/1ieZXPGzket6XynBCztsiYw)** 
## 操作方法
* 找到设备系统设置中的 `开发者选项` （没有的可以试试多点几下 `关于手机`，或搜索 `"您的设备型号"+开发者选项`）
* 开启  `开发者选项` 中的 `Android 调试` 并将设备与具备ADB工具的计算机连接
* **完整**解压缩先前下载的压缩包（.zip格式）
* Linux用户执行解压后的 `apply.sh` ,Windows用户执行解压后的 `apply.cmd` 或 `apply` 
* 如果`正在尝试启用免ROOT模式......`下方的提示包含 `Success:`，应该就成功了，如果出现`java.lang.IllegalStateException:`那么请检查您系统设置中`账户`中的账户是否**全部**删除了（需要全部删除，免ROOT启用后，可以再手动加回去）（实在删不掉的账户，可以试试先备份相关的应用数据以后卸载相关应用，成功后再恢复备份）
* ###### [免ROOT疑难解答](https://wiki.playhi.cf/index.php?title=%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94_For_%E7%94%A8%E6%88%B7_-_FreezeYou#.E5.85.8DROOT.E6.BF.80.E6.B4.BB)
## 操作截图
![截图](https://app.playhi.cf/freezeyou/pictures/20180207104242.png)
## 更多资料
* [AutumnBox](https://atmb.top/) 现已支持便捷启用 FreezeYou! 免ROOT模式。
* 核心代码：`adb shell dpm set-device-owner cf.playhi.freezeyou/.DeviceAdminReceiver`
## 需要帮助
* 如有疑问，可以 [加入QQ群](https://shang.qq.com/wpa/qunwpa?idkey=1b94199f20fa607ca03d33a8b53f37203fbf721e84900a7e20d89ba5a6fd3da5) 或 前往`酷安FreezeYou!评论区` 或 至[论坛](https://forum.playhi.cf/forum.php?mod=forumdisplay&fid=58) 提问。