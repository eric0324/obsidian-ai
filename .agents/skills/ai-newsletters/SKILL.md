# /ai-newsletters — AI 電子報摘要

每日 AI 電子報策展，從多個來源擷取並整理 AI 新聞。

## 資料來源
- **TLDR AI**: https://bullrich.dev/tldr-rss/ai.rss
- **The Rundown AI**: https://rss.beehiiv.com/feeds/2R3C6Bt5wj.xml

## 工作流程
1. **擷取**: 從 RSS 來源取得今天的內容（並行抓取兩個 RSS feed）
   - 如果 RSS 失敗，備援方案：使用 WebSearch 搜尋當日 AI 新聞
2. **去重**: 用 80%+ 關鍵字重疊檢測重複新聞
3. **排序**: 按以下權重排名
   - AI 相關性 (40%)
   - 生產力相關性 (25%)
   - 時效性 (20%)
   - 新穎度 (15%)
4. **產出**: 儲存到 `50_資源/電子報/YYYY-MM/YYYY-MM-DD_AI新聞.md`

## 輸出格式
使用 `ai-newsletters/TEMPLATE.md` 的格式。

## 規則
- 每篇新聞附上原始連結
- 加入一句話的「為什麼重要」
- 可選：加入個人行動建議
- 如果來源無法存取，標註並繼續處理其他來源
