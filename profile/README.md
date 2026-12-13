# Espalio

## 發行簽章公鑰指紋

Espalio 的發行套件（ https://github.com/Espalio/espalio-releases ）以下列 ed25519 金鑰簽章。
安裝前請核對安裝程式顯示的 key id 與此處相同。

| 用途 | key id | 公鑰（hex） |
|---|---|---|
| 主鑰（日常發版） | ed25519:a7a0ba9587f47974 | d921755f91df8a9c34d857de11da2b1b16ed41bb0b3cc745cedcf53c1005facd |
| 備援鑰（緊急換鑰） | ed25519:eb7d4bfd63a63398 | 63685261782a510bc6a2d7855100da604e807bbb70ddf55623393bdbbbf3543b |

## 安裝檔 SHA-256

從 https://github.com/Espalio/espalio-releases/releases 下載安裝檔後，請核對 SHA-256 與下表相同（PowerShell：`Get-FileHash -Algorithm SHA256 <檔案>`）。

| 版本 | 檔案 | SHA-256 |
|---|---|---|
| 0.1.16 | espalio-setup-0.1.16.exe | f4f2751e437a2b55ef60f5e944b5809ce80f364a2d094a2799cd9131a95d966f |
| 0.1.15 | espalio-setup-0.1.15.exe | e5d65d2d4f8e497d8f2ab5e2c921044ba2122eab9e0a4d9a3374efb0613cf13e |
| 0.1.14 | espalio-setup-0.1.14.exe | 85d3eb2058756c8be8fd5865bd72b0651a4fabbc591b34911285dc1e435fbc81 |

最後更新：2026-12-13
