# /ai-products — AI 產品發佈追蹤

追蹤最新的 AI 產品發佈和開源專案。

## 資料來源
- **Product Hunt**: https://www.producthunt.com/feed
- **Hacker News**: Algolia API (`tags=show_hn,front_page&query=AI`)
- **GitHub Trending**: Python RSS 或 trending page
- **Techmeme**: https://www.techmeme.com/river

## 工作流程
1. **擷取**: 從各來源取得最新 AI 相關產品
2. **篩選**: 只保留 AI/ML 相關的產品
3. **去重**: 跨來源去除重複項目
4. **標準化**: 統一互動指標格式
5. **產出**: 儲存到 `50_資源/產品發佈/YYYY-MM/YYYY-MM-DD_AI產品.md`

## 輸出格式
使用 `ai-products/TEMPLATE.md` 的格式。
