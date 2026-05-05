# MediaPlayer
本專案是一個基於 C# Windows Forms 開發的影音播放應用程式。整合了 Windows Media Player (WMP) 控制項，支援播放多種常見的影片格式（如 WMV、MP4、AVI）。介面設計強調邏輯性，在使用者選取檔案後才會啟用播放控制按鈕，確保操作流程正確且直覺。

執行說明
選取影片：點擊「瀏覽 (Browser)」按鈕，支援過濾 WMV、MP4、AVI 等格式。選取後，系統會自動載入影片路徑並初始化控制按鈕。

播放控制：

播放 (Play)：開始播放目前載入的影音檔案。

暫停 (Pause)：在不重置進度的情況下暫停播放。

停止 (Stop)：停止播放並將進度歸零。

動態介面：初始狀態下播放按鈕為禁用 (Disabled)，待檔案正確載入後才開放使用，有效防止空路徑報錯。
<img width="473" height="341" alt="image" src="https://github.com/user-attachments/assets/b274af9b-2f5f-49c8-9f1e-0fc1f0a14cee" />
