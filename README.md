# tokaChat

聊天、加入與離開訊息、死亡訊息插件。

[English](#english)

本插件不註冊獨立指令，聊天、進出與死亡訊息由事件處理。

## 主要功能

- **聊天格式**：`[所在區域]名牌>>內容`；不在任何區域時顯示「領外-世界」。
- **進出訊息**：首次加入、加入、離開，依離開原因顯示不同文字。
- **死亡訊息**：依死因顯示。
- **Discord 互通**：聊天、進出、死亡訊息送到 Discord，已綁定帳號的 Discord 使用者在聊天頻道的發言會顯示在遊戲內，頻道中的原訊息會刪除，改以遊戲的格式重送。

## 權限

| 權限 | 內容 | 預設 |
| --- | --- | --- |
| `tokachat.speak` | 在聊天中發言 | 所有人 |

## 設定 config.yml

修改後重新啟動。訊息文字在語系檔。

| key | 預設 | 說明 |
| --- | --- | --- |
| `language` | `zh-TW` | 訊息語言 |
| `server-name` | `幻月服` | 進出訊息中的伺服器名稱 |
| `discord.chat`、`presence`、`deaths`、`inbound` | `true` | 各項 Discord 轉送開關 |
| `discord.emoji-as-text` | `true` | 遊戲字型無法顯示的表情符號改成名稱 |
| `transfers` | 空 | 轉移伺服器時，位址對應的顯示名稱 |

## 依賴

### 必要

| 項目 | 用途 |
| --- | --- |
| Nukkit | 伺服器核心 |

### 選用

| 項目 | 用途 |
| --- | --- |
| tokaDiscordLink | 與 Discord 聊天頻道互通 |
| tokaDisplay | 聊天中顯示名稱標籤 |
| tokaRegions | 顯示玩家所在區域名稱 |

jar 內已包含，不需另外安裝：tokaI18n（GPL-3.0）、SnakeYAML（Apache-2.0）。

Java 版本見 `pom.xml`。建置：`build.ps1`。

## 授權

以 [GNU General Public License v3.0](LICENSE) 授權。

Copyright © zisunny104 與貢獻者。

---

# English

Chat format, join and quit messages, and death messages for Nukkit, with optional Discord bridging.

Set `language: en-US` in `config.yml` for English in-game text.

| Item | Description |
|---|---|
| `tokachat.speak` | Permission to talk in chat (everyone by default) |
| `server-name` | Server name shown in join and quit messages |
| `discord.*` | Switches for forwarding chat, presence and deaths, showing messages of linked Discord users in game (the original is deleted and repeated in the game's style), and emoji as text |
| `transfers` | Display names for transfer addresses |

There are no player commands. Restart after changing `config.yml`.

## Dependencies

**Required**

| Item | Used for |
|---|---|
| Nukkit | Server core |

**Optional**

| Item | Used for |
|---|---|
| tokaDiscordLink | Discord chat bridge |
| tokaDisplay | Name tags in chat |
| tokaRegions | Region name of the player |

Bundled libraries are listed in the Chinese section above. Java version: see `pom.xml`. Build: `build.ps1`.

## License

[GNU General Public License v3.0](LICENSE). Copyright © zisunny104 and contributors.
