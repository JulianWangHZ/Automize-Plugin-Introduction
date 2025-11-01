# Automize 插件 - E2E 定位器指南

一份全面的指南，介紹如何使用 Automize Chrome 擴充功能來高效地進行 E2E 測試定位器識別和 Web 自動化腳本開發。

[English Version](README.md) | [中文版本](README.zh.md)

## 什麼是 Automize？

[Automize](https://chromewebstore.google.com/detail/automize-testingscraping/iebfoaldapgggcpjialmbnhcendcnkpi) 是一個 Chrome 擴充功能，透過智慧元素選擇和多種格式的程式碼產生功能，簡化 Web 自動化腳本開發流程。專為端對端測試和 Web 爬蟲場景設計，Automize 消除了手動編寫定位器的繁瑣過程，使開發者能夠快速識別和驗證元素選擇器。

## 主要功能

- **智慧元素選擇**：透過分析 DOM 結構的先進演算法自動產生穩健的選擇器
- **多語言匯出**：將自動化腳本匯出為 Playwright (JavaScript/Python)、Puppeteer、Cypress、Selenium、原生 JavaScript、CSS 或 XPath
- **Iframe 支援**：原生處理 iframe 上下文，自動偵測並產生選擇器
- **選擇器驗證**：即時驗證功能，當選擇器無法匹配目標元素時發出警報
- **內建測試執行器**：直接在瀏覽器中執行記錄的操作，在程式碼匯出前驗證工作流程

## 安裝

### 步驟 1：從 Chrome 線上應用程式商店安裝

1. 造訪 [Automize Chrome 線上應用程式商店頁面](https://chromewebstore.google.com/detail/automize-testingscraping/iebfoaldapgggcpjialmbnhcendcnkpi)
2. 點擊 **"加到 Chrome"**
3. 在彈出的對話框中點擊 **"新增擴充功能"** 確認安裝

### 步驟 2：存取 Automize

安裝後，Automize 已整合到 Chrome DevTools 中。您可以透過以下方式存取：

1. 開啟任意網頁
2. 按 `F12` 或右鍵點擊並選擇 **"檢查"** 以開啟 DevTools
3. 在 DevTools 面板中找到 **"Automize"** 標籤頁

## 示範影片

觀看 Automize 的實際操作示範：

[![Automize 示範](https://github.com/user-attachments/assets/712efa94-612c-48e1-8ef9-c4c9b70a10ae)](https://github.com/user-attachments/assets/712efa94-612c-48e1-8ef9-c4c9b70a10ae)

## 如何使用 Automize 進行 E2E 定位器識別

### 基本工作流程

1. **開啟目標網頁**
   - 導航到您想要自動化或測試的網站
   - 開啟 Chrome DevTools (F12)

2. **啟用 Automize**
   - 在 DevTools 中點擊 **"Automize"** 標籤頁
   - 擴充功能將準備好擷取您的互動

3. **選擇元素**
   - 在網頁上點擊任意元素
   - Automize 基於 DOM 分析自動產生穩健的選擇器
   - 在 DevTools 面板中檢視產生的選擇器
   - 如需優化，可使用 Automize 的互動介面進行精調

4. **驗證選擇器**
   - Automize 即時驗證選擇器
   - 如果選擇器不匹配目標元素，您會收到警報
   - 預覽選擇器如何在頁面上匹配元素

5. **匯出程式碼**
   - 從匯出選項中選擇您喜歡的框架/語言
   - 直接將產生的程式碼複製到您的專案中

### 進階功能

#### 處理 Iframe

Automize 自動偵測並與 iframe 協作：
- 點擊 iframe 內的元素
- Automize 將產生適當的選擇器
- 匯出包括 iframe 上下文處理程式碼

#### 測試執行器

1. 在 Automize 中記錄您的互動
2. 使用內建測試執行器重播操作
3. 在匯出前驗證一切正常
4. 將已驗證的腳本匯出到您選擇的框架

## 支援的框架和語言

Automize 支援匯出為：

- **Playwright** (JavaScript 和 Python)
- **Puppeteer**
- **Cypress**
- **Selenium**
- **原生 JavaScript**
- **CSS 選擇器**
- **XPath**

## 使用場景

### E2E 測試
- 透過程式化方式產生可靠的定位器，加速測試腳本開發
- 在實施測試前驗證選擇器準確性，減少除錯時間

### Web 爬蟲
- 識別並驗證資料擷取管道所需的選擇器
- 處理複雜的 DOM 結構，包括動態載入的內容
- 自動處理 iframe 上下文和巢狀元素階層結構

### 開發效率
- 透過自動產生和驗證消除手動編寫選擇器的過程
- 利用穩定的 DOM 屬性確保選擇器的可維護性
- 獲得關於選擇器有效性的即時回饋，在開發過程中快速迭代

## 最佳實務

1. **驗證選擇器**：充分利用 Automize 的驗證功能，確保在匯出程式碼前選擇器準確性
2. **匯出前測試**：使用內建測試執行器驗證工作流程，在開發早期發現問題
3. **處理動態內容**：優先選擇穩定的屬性（data-testid、aria-labels），避免頻繁變化的類名
4. **選擇器穩定性**：優先使用在頁面狀態變化時仍保持有效的選擇器，避免依賴脆弱的 DOM 結構

## 其他資源

- **官方網站**：[automize.dev](https://automize.dev/#features)
- **Chrome 線上應用程式商店**：[下載 Automize](https://chromewebstore.google.com/detail/automize-testingscraping/iebfoaldapgggcpjialmbnhcendcnkpi)
- **支援**：help@automize.dev

## 貢獻

歡迎對本文件進行改進。請考慮：
- 提交包含問題、建議或更正的問題
- 分享使用案例和實踐範例
- 提出對文件結構或內容的改進建議

## 授權

本文件僅供教育和參考目的提供。Automize 是透過 Chrome 線上應用程式商店分發的專有工具。

---

**系統需求**：Automize 需要支援 DevTools 存取權限的 Google Chrome 瀏覽器。確保您的瀏覽器已更新至最新版本以獲得最佳功能體驗。
