### Windows Logon Type

- Logon Type 2 Interactive
  交互登录。最常见的登录方式。
- Logon Type 3 – Network
  网络登录。最常见的是访问网路共享文件夹或打印机。IIS认证也属于Logon Type 3 。
- Logon Type 4 – Batch
  计划任务。
- Logon Type 5 – Service
  服务。某些服务用一个域账号来运行的，出现Failure常见的情况是管理员跟换了域密码但是忘了更改service的密码。
- Logon Type 7 – Unlock
  解除屏幕锁定。
- Logon Type 8 – NetworkCleartext
  网络明文登录。
- Logon Type 9 – NewCredentials
  新身份登录通常发生在RunAS方式运行的某程序时的登录验证。
- Logon Type 10 – RemoteInteractive
  远程登录。
- Logon Type 11 – CachedInteractive
  为方便笔记本用户，计算机会缓存前十次成功登录的登录。

### 常见事件ID

- 4624，表示成功登陆的用户。
- 4625，表示登陆失败的用户。
- 4672，表示授予了特殊权限。
- 4720、4722、4723、4724、4725、4726、4738、4740，表示当用户帐号发生创建，删除，改变密码时的事件记录。
- 4727、4737、4739、4762，表示当用户组发生添加、删除时或组内添加成员。

### 特殊检索

- ##### Audit Process Creation (592/4688)

  启用"审核进程创建"时记录4688的情况下（系统默认是关闭的，需要手动开启），Windows 7、Windows Server 2008及以上版本，会在每次创建一个进程时会把事件以Event ID为4688记录到windows安全日志中。（Windows XP/2003的Event ID为592）

  Windows事件查看器位置：Applications and Services Logs\Microsoft\Application-Experience\Program-Inventory

  `wevtutil qe security /rd:true /f:text /q:"Event[System[(EventID=4688)]]" `

- ##### Program Inventory Event Log

  Program Inventorywin7及以上存在，主要用于记录软件活动摘要、安装的程序、安装的Internet Explorer加载项、更新的应用程序、已删除的应用程序。

  文件夹中位置：C:\Windows\System32\winevt\Logs\Microsoft-Windows-Application-Experience%4Program-Telemetry.evtx

  - 800 (summary of software activities)
  - 900 & 901 (new Internet Explorer add-on)
  - 903 & 904 (new application installation)
  - 905 (updated application)
  - 907 & 908 (removed application)

  `wevtutil qe /f:text Microsoft-Windows-Application-Experience/Program-Inventory`

- ##### Program-Telemetry Event Log（500/505）

  win7及以上存在，在应用程序启动时为应用程序处理应用程序兼容性缓存请求。

  在Windows事件查看器的位置：Applications and Services Logs\Microsoft\Application-Experience\Program-Telemetry

  `wevtutil qe /f:text Microsoft-Windows-Application-Experience/Program-Telemetry`

### 参考链接/更多日志说明

[安全审核 | Microsoft Learn](https://learn.microsoft.com/zh-cn/windows/security/threat-protection/auditing/advanced-security-auditing-faq)
