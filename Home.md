# DFIR：Digital Forensics and Incident Response

## Windows

## 现场保存

```powershell
systeminfo >c:\sysinfo.txt
netstat -ano >c:\net.txt
tasklist >c:\task.txt
net user >c:\user.txtxcopy %systemroot%\system32\winevt\logs\*  C:\eventlog
reg export <keyname> <filename>
```

Process Monitor [[[More]](https://learn.microsoft.com/en-us/sysinternals/downloads/procmon)](https://learn.microsoft.com/en-us/sysinternals/downloads/procmon) 

Autoruns [[[More]](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns)](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns)

Tcpview [[[More]](https://learn.microsoft.com/zh-cn/sysinternals/downloads/tcpview)](https://learn.microsoft.com/zh-cn/sysinternals/downloads/tcpview)

DumpIt [[[More]](https://dumpit.soft32.com/free-download/?nc&dm=2)](https://dumpit.soft32.com/free-download/?nc&dm=2)

## Windows事件日志

Windows事件查看器：win+R > eventvwr.msc

##### 位置

> C:\Windows\System32\winevt

##### Windows Logon Type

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

##### 常见事件ID

- 4624，表示成功登陆的用户。
- 4625，表示登陆失败的用户。
- 4672，表示授予了特殊权限。
- 4720、4722、4723、4724、4725、4726、4738、4740，表示当用户帐号发生创建，删除，改变密码时的事件记录。
- 4727、4737、4739、4762，表示当用户组发生添加、删除时或组内添加成员。

##### 参考链接

[[安全审核 | Microsoft Learn](https://learn.microsoft.com/zh-cn/windows/security/threat-protection/auditing/advanced-security-auditing-faq)](https://learn.microsoft.com/zh-cn/windows/security/threat-protection/auditing/advanced-security-auditing-faq)

##### 特殊检索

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

##### 工具

Log Parser [[[Download]](https://www.microsoft.com/en-us/download/details.aspx?id=24659)](https://www.microsoft.com/en-us/download/details.aspx?id=24659)

LogParser Lizard [[[Download]](https://www.lizard-labs.com/log_parser_lizard.aspx)](https://www.lizard-labs.com/log_parser_lizard.aspx)

Event Log Explorer [[[Download]](https://event-log-explorer.en.softonic.com/)](https://event-log-explorer.en.softonic.com/)

## Recent

win+r 输入 recent

最近文件列表

## Prefetch

预读取文件，pf文件包含了可执行文件的名称、路径、调用DLL文件的列表、上次执行时间、运行次数等信息。当用户首次运行某个应用程序的时候，Windows操作系统的Windows Cache Manager程序会跟踪记录应用程序启动过程中所需的代码和数据（主要是DLL)，然后由一个名为NTKRNLPA.exe的核心进程将在内存中跟踪的数据以pf文件的形式保存下来。当用户下一次运行相同程序时候，系统会首先读取pf文件将必要的数据和代码加载到内存中，以加快程序的启动过程。

##### 位置 

> %SystemRoot%\Prefetch（Win 7 - 128个条目，Win 8/10 - 1024个条目）

##### 工具

PECmd [[[Download]](https://github.com/EricZimmerman/PECmd)](https://github.com/EricZimmerman/PECmd)

## Windows Error Reporting

应用错误、内核故障、无响应的应用程序及其他应用特定问题

##### 位置

> C:\ProgramData\Microsoft\Windows\WER\ReportArchive

> C:\Users\XXX\AppData\Local\Microsoft\Windows\WER\ReportArchive

> C:\ProgramData\Microsoft\Windows\WER\ReportQueue

> C:\Users\XXX\AppData\Local\Microsoft\Windows\WER\ReportQueue

## Remote Desktop Protocol Cache

RDP连接缓存，保存连接界面的bitmap，仅保存在客户端上，不保存在服务端

##### 位置

> C:\Users\\<user>\AppData\Local\Microsoft\Terminal Server Client\Cache

##### 工具

BMC-Tools [[[Download]](https://github.com/ANSSI-FR/bmc-tools)](https://github.com/ANSSI-FR/bmc-tools) 

RDP Cache Stitcher：可将bitmap文件进行拼图操作 [[[Download]](https://github.com/BSI-Bund/RdpCacheStitcher)](https://github.com/BSI-Bund/RdpCacheStitcher)

## LNK

LNK快捷方式文件是其中一种Shell Item，当用户通过支持该功能的应用程序访问文件时，Windows操作系统会自动创建这类文件，也可以手动创建。LNK快捷方式文件通常包含已访问文件的一些元素据，比如文件名、文件大小、原始路径、时间戳、卷及系统信息（如驱动器类型及系统主机名）、网络信息（如网络共享路径）。

##### 工具

LECmd [[[Download]](https://github.com/EricZimmerman/LECmd)](https://github.com/EricZimmerman/LECmd)

##### 示例

- 用户搜索 lnk：用户在资源管理器中搜索的对象会在下目录下生成 lnk 文件，可用来进行分析

  > C:\Users\\<user>\AppData\Roaming\Microsoft\Windows\Recent\

## Jump Lists

Jump Lists包含了最近访问应用和文件的记录信息，Windows下会记录两种Jump Lists

- AUTOMATICDESTINATIONS-MS

  > C:\Users\\<user>\AppData\Roaming\Microsoft\Windows\Recent\AutomaticDestinations

- CUSTOMDESTINATIONS-MS

  > C:\Users\\<user>\AppData\Roaming\Microsoft\Windows\Recent\CustomDestinations

##### 工具

JLECmd [[Download]](https://github.com/EricZimmerman/JLECmd)

JumpList Explorer [[Download]](https://ericzimmerman.github.io/#!index.md)



## 注册表

#### WordWheelQuery

> \HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\WordWheelQuery

用户在资源管理器（Explorer）中的搜索历史记录。

MRUListEx是注册表中的一个值，按顺序给出了最近常被访问的元素，本质上是资源管理器中的搜索顺序。

#### ShimCache（AppCompatCache）

> HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\AppCompatCache

用来识别应用程序兼容性问题。缓存数据跟踪文件路径、大小、上次修改时间和是否被执行（取决于操作系统）。

##### 工具

AppCompatCacheParser [[Download]](https://github.com/EricZimmerman/AppCompatCacheParser/)

#### UserAssist

> HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist

> HKEY_USERS\\<sid>\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist

跟踪在资源管理器中打开的可执行文件和完整路径，保存了windows执行的程序的运行次数和上次执行日期和时间。命令行执行的程序不会保存在注册表中。

##### 工具

UserAssistView [[[Download]](https://www.nirsoft.net/utils/userassist_view.html)](https://www.nirsoft.net/utils/userassist_view.html)

#### MUICache

> HKEY_CURRENT_USER\Software\Classes\Local Settings\Software\Microsoft\Windows\Shell\MuiCache

> HKEY_USERS\\<sid>\Software\Classes\Local Settings\Software\Microsoft\Windows\Shell\MuiCache

每次开始使用新的应用程序时，Windows都会自动从exe文件的版本资源中提取应用程序名，并将其存储在名为MuiCache的注册表项中，供以后版本更新使用。

#### RunMRU

> HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU

> HKEY_USERS\\<sid>\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU

保存Win+R启动程序的历史记录。

#### AppCompatFlags Registry Keys

> HKCU\Software\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\Layers

保存所有以兼容模式启动的程序，包括以管理员身份运行的程序。

#### Background Activity Moderator (BAM)

> HKLM\SYSTEM\CurrentControlSet\Services\bam\UserSettings\{SID}

BAM是一个控制后台应用程序活动的Windows服务，该服务存在于windows10 version 1709及以后版本中，记录包含了程序路径和上次执行日期和时间，其中执行日期键值类型为 FILETIME(64bit little Endian)

## 容器取证

https://www.4hou.com/posts/PWBn

## 内存取证

#### 工具

Volatility



---

## Linux

## CAINE
