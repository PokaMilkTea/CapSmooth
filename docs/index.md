---
title: Support
---

# CapSmooth

[繁體中文](#zh-hant) · [Privacy Policy](privacy)

CapSmooth displays video from a USB capture card on your Mac and doubles the frame rate using frame interpolation.

## Requirements

- A Mac with Apple silicon running macOS 26 or later.
- A UVC-compatible USB capture card that requires no additional drivers.

## Frequently asked questions

**Why is there no picture?**
Make sure CapSmooth has camera access in System Settings › Privacy & Security › Camera.
We recommend connecting the USB capture card directly to your Mac rather than through a USB hub to reduce the risk of bandwidth or connection issues.
If you're using a PlayStation, turn off HDCP in Settings › System › HDMI.

**Why is there no sound?**
Make sure CapSmooth has microphone access in System Settings › Privacy & Security › Microphone.

**Does frame interpolation add latency?**
Yes. CapSmooth must wait for the next source frame before it can generate an intermediate frame. This adds approximately one source frame of latency, plus processing time. For a 30 fps game, one source frame lasts about 33 ms.
Frame interpolation is best suited to games where visual smoothness matters more than response time. For latency-sensitive games, we recommend pressing ⌘I to turn interpolation off.

**What are the keyboard shortcuts?**

| Key | Action |
|---|---|
| Esc | Show or hide the control panel |
| ⌘F | Toggle full screen |
| ⌘I | Turn frame interpolation on or off |
| Space | Take a screenshot |
| R | Save a replay clip |

You can change the screenshot and replay shortcuts in Settings.

**I purchased Screenshots and Instant Replay on another Mac. How do I restore my purchase?**
Open CapSmooth › Settings › General and click Restore Purchase to restore access to Screenshots and Instant Replay.

## Contact

Need help or found a problem? [Open an issue](https://github.com/PokaMilkTea/CapSmooth/issues) and include your Mac model, macOS version, and capture card model.

---

<a id="zh-hant"></a>

## 繁體中文

# CapSmooth

[隱私權政策](privacy)

CapSmooth 將 USB 擷取卡傳來的畫面顯示在 Mac 上，並透過補幀技術將畫面幀率提升至兩倍。

### 需求

- 搭載 Apple 晶片、執行 macOS 26 或以上版本的 Mac。
- 支援 UVC、無須額外安裝驅動程式的 USB 擷取卡。

### 常見問題

**為什麼沒有畫面？**
請確認已在「系統設定 › 隱私權與安全性 › 相機」允許 CapSmooth 存取相機。
建議將 USB 擷取卡直接連接在 Mac 主機上，避免透過 USB 集線器以確保傳輸頻寬穩定。
如果使用 PlayStation，請在「設定 › 系統 › HDMI」關閉 HDCP。

**為什麼沒有聲音？**
請確認已在「系統設定 › 隱私權與安全性 › 麥克風」允許 CapSmooth 存取麥克風。

**補幀會增加延遲嗎？**
會。CapSmooth 必須等待下一張來源畫面，才能產生中間畫面，因此會增加約一張來源畫面的延遲，再加上處理時間。以 30 fps 的遊戲為例，一張來源畫面的時間約為 33 ms。

補幀適合重視畫面流暢度、對反應時間要求較低的遊戲。遊玩對延遲較敏感的遊戲時，建議按 ⌘I 關閉補幀。

**有哪些快捷鍵？**

| 按鍵 | 功能 |
|---|---|
| Esc | 顯示或隱藏控制面板 |
| ⌘F | 切換全螢幕 |
| ⌘I | 開啟或關閉補幀 |
| 空白鍵 | 截圖 |
| R | 儲存錄影回放片段 |

截圖與錄影回放的快捷鍵可在「設定」中更改。

**我在另一台 Mac 買過「截圖與錄影回放」，如何恢復購買？**
開啟「CapSmooth › 設定 › 一般」，按一下「恢復購買」，即可恢復使用「截圖與錄影回放」。

### 聯絡

需要協助或發現問題？請[建立 Issue](https://github.com/PokaMilkTea/CapSmooth/issues)，並附上 Mac 型號、macOS 版本及擷取卡型號。
