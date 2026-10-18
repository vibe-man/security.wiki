
* **Rootkit（根套件／隱匿型惡意程式）**
Rootkit（根套件）

1. 定義

Rootkit 是一種具有隱匿能力的惡意軟體，主要用於隱藏自身活動，並協助攻擊者維持對受感染系統的未經授權存取。

2. 主要特徵

```
隱匿性： 隱藏檔案、程序或網路連線。
高權限： 部分 Rootkit 可取得或利用系統高權限。
持續性： 可能在系統重新開機後繼續運作。
反偵測： 可能干擾防毒軟體及系統監控工具。
```

3. 常見類型

```
User-mode Rootkit： 運作於使用者模式。
Kernel-mode Rootkit： 運作於作業系統核心。
Bootkit： 針對開機流程或開機載入程式。
Firmware Rootkit： 潛藏於裝置韌體。
Hypervisor Rootkit： 利用或操控虛擬化層。
```

4. 偵測與防禦

```
使用可信任的防毒軟體或離線掃描工具。
定期更新作業系統與韌體。
啟用 Secure Boot（安全開機）。
限制管理員權限並避免安裝不明軟體。
若確認感染，視情況重新安裝系統或進行韌體復原。
```
5. 與其他惡意軟體的差異

Rootkit 的主要特徵是隱藏惡意活動或維持隱匿存取，與主要著重於感染、傳播或偽裝的病毒、蠕蟲及木馬有所不同。

6. 相關術語
Malware、Kernel Mode、Privilege Escalation、Bootkit、UEFI、Secure Boot、EDR。