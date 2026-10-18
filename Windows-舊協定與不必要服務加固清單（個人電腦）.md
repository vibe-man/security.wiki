
Windows 舊協定與不必要服務加固清單（個人電腦）

| # | 項目 | 風險 | 怎麼關／設定方式 |
| --- | --- | --- | --- |
| 1 | SMBv1 | 已知可被蠕蟲利用的舊檔案共用協定 | `Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol` |
| 2 | SMB 簽章 | 未簽章的檔案共用流量可被竄改 | `Set-SmbClientConfiguration -RequireSecuritySignature $true` |
| 3 | 匿名共用／Guest | 可被匿名列出帳號與共用 | `RestrictAnonymous=1`、`Disable-LocalUser Guest` |
| 4 | LLMNR | 區網可被假冒騙取密碼雜湊 | 登錄 `DNSClient\EnableMulticast=0` |
| 5 | NetBIOS over TCP/IP | 同 LLMNR | 網卡 WINS 分頁停用，或設定 `NetbiosOptions=2` |
| 6 | mDNS（選用） | 區網名稱可被假冒 | 登錄 `Dnscache\Parameters\EnableMDNS=0` |
| 7 | WPAD | 可被導向惡意 Proxy | 設定 → Proxy → 關閉「自動偵測設定」 |
| 8 | SSL 2/3、TLS 1.0/1.1 | 加密強度不足 | 在 SCHANNEL 中停用對應協定，設定 `Enabled=0` |
| 9 | UPnP／SSDP | 程式可自行開放連接埠、暴露裝置 | 停用 `upnphost`、`SSDPSRV` 服務 |
| 10 | NTLMv1／LM | 雜湊容易破解 | 設定 `LmCompatibilityLevel=5` |
| 11 | WDigest | 可能讓明文認證資料留在記憶體 | 設定 `UseLogonCredential=0`；若為 `1`，應進一步調查 |
| 12 | LSA 保護 | 未開啟時憑證較易被讀取 | Windows 安全性 → 裝置安全性 → 核心隔離相關設定，啟用 LSA 保護 |
| 13 | 遠端登錄 | 可被遠端讀寫登錄 | 停用 `RemoteRegistry` 服務 |
| 14 | WinRM | 可被遠端執行指令 | 不需要遠端管理時，停用 WinRM；`Disable-PSRemoting -Force` 不等同停用 WinRM 服務 |
| 15 | 遠端協助 | 多一個遠端入口 | 系統內容 → 遠端 → 取消「允許遠端協助連線」 |
| 16 | 遠端桌面 RDP | 常見遠端入侵入口 | 設定 `fDenyTSConnections=1`；若需使用，啟用 NLA 並限制存取來源 |
| 17 | Print Spooler（選用） | 歷年漏洞多 | 不需要列印時，停用 `Spooler` 服務 |
| 18 | PowerShell 2.0 | 缺少部分現代記錄能力，可能被用於規避偵測 | 移除 `MicrosoftWindowsPowerShellV2Root` 選用功能 |
| 19 | PowerShell 記錄 | 未開啟時不利於事後調查 | 群組原則或登錄啟用 `EnableScriptBlockLogging=1` |
| 20 | Windows Script Host | `.vbs`／`.js` 惡意附件可能執行腳本 | 設定 `Windows Script Host\Settings\Enabled=0`；注意可能影響合法腳本 |
| 21 | `.hta` 等腳本檔關聯 | 雙擊可能直接執行程式碼 | 將預設開啟程式改為記事本，或透過政策限制執行 |
| 22 | Office 巨集 | 惡意文件常見載體 | Office 信任中心限制巨集，優先封鎖來自網際網路的巨集 |
| 23 | 自動執行／自動播放 | 隨身碟或其他媒體可能觸發自動執行 | 設定 `NoDriveTypeAutoRun=255`，並透過政策停用自動播放 |
| 24 | Telnet、TFTP 等舊功能 | 可能使用明文傳輸或帶來不必要的攻擊面 | 使用 `Disable-WindowsOptionalFeature` 停用不需要的選用功能 |
| 25 | 防火牆輸入規則 | 不明規則可能暴露服務或形成後門 | 使用 `Get-NetFirewallRule` 檢查允許輸入連線的規則 |
| 26 | DCOM | 可被遠端呼叫 COM 物件，停用可能影響系統功能 | 登錄 `HKLM\SOFTWARE\Microsoft\Ole\EnableDCOM="N"`；