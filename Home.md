
* [外部連線檢查](https://github.com/vibe-man/security/wiki/%E5%A4%96%E9%83%A8%E9%80%A3%E7%B7%9A%E6%AA%A2%E6%9F%A5)

* [設定檢查](https://github.com/vibe-man/security/wiki/%E8%A8%AD%E5%AE%9A%E6%AA%A2%E6%9F%A5)

***


* **WinRM 是 Windows Remote Management（Windows 遠端管理），讓管理員能從另一台電腦對這台執行指令。**


```
功能

遠端執行 PowerShell 指令（Enter-PSSession、Invoke-Command）。
遠端讀取或修改系統設定、服務、程序。
企業或 IT 人員用它管理一批電腦，不用一台一台坐到面前操作。
埠號

TCP 5985：HTTP（未加密傳輸，但驗證和內容層有加密）。
TCP 5986：HTTPS。
為什麼要關心它

如果被開啟並且對外開放，攻擊者拿到帳號密碼就能遠端執行指令，是常見的橫向移動方式。
個人電腦通常用不到。
```

* BIOS 安全性

* Portmaster / sysmno

* 異常流量

* 路由器攔截

* 異常寫入
