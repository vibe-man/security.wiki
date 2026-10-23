**CVE（Common Vulnerabilities and Exposures） 是「公開漏洞的身分證號碼」，讓全世界提到同一個漏洞時用同一個名字。**

誰在管：MITRE 從 1999 年開始營運，經費來自美國 CISA。實際發號碼的是全球數百個 CNA（編號授權單位），包括微軟、Google、Cisco 等廠商，台灣的 TWCERT/CC 也是。

**格式：CVE-年份-流水號，例如 CVE-2017-11882。年份是登記的年份，不一定是發現的年份；流水號可以是 4 位數以上。**

內容：只有簡短描述、受影響的產品和參考連結。CVSS 分數、修補方式等細節是 NIST 的 NVD（https://nvd.nist.gov/ ）或廠商補上的。

限制：

有 CVE 不代表一定有人在攻擊；要看有沒有被實際利用，查 CISA KEV。

沒有 CVE 不代表沒有漏洞，很多小軟體或未公開的漏洞根本沒登記。

數量很多，每年新增超過 4 萬個，所以要靠 CVSS 和 KEV 排優先順序。

對你來說，最常碰到的情況是 Windows Update 的 KB 說明裡列出修了哪些 CVE，或 Defender 偵測名稱裡帶 CVE（代表攔到利用那個漏洞的檔案）。



CVE 是全世界共通的主要編號，其他編號大多會對應回 CVE。不過你還是可能看到這幾種：


| 編號 | 誰發的 | 例子 | 什麼時候會看到 |
|---|---|---|---|
| CVE | MITRE／CVE 計畫（主要） | `CVE-2017-11882` | 幾乎所有地方 |
| KB／MSRC | 微軟 | `KB5031354` | Windows Update；一個 KB 可能修復多個 CVE |
| GHSA | GitHub | `GHSA-xxxx-xxxx-xxxx` | npm、pip 套件漏洞；OSV-Scanner 會顯示 |
| EUVD | 歐盟 ENISA | `EUVD-2025-12345` | 歐盟漏洞資料庫，2025 年起 |
| CNVD／CNNVD | 中國 | `CNVD-2024-12345` | 中國廠商的漏洞公告 |
| TVN | 台灣 TWCERT/CC | `TVN-202401001` | 台灣廠商產品的漏洞公告 |
| JVN | 日本 | `JVN#12345678` | 日本廠商產品的漏洞公告 |
| 廠商自己的編號 | Cisco、Fortinet 等 | `FG-IR-24-015` | 網路設備廠商發布的安全公告 |


另外有兩個不是編號、但常一起出現的：CVSS 是嚴重程度分數，CISA KEV 是「已確認被實際攻擊利用」的 CVE 清單（https://www.cisa.gov/known-exploited-vulnerabilities-catalog ），排修補優先順序時很好用。