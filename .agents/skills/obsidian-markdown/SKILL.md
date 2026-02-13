# obsidian-markdown — Obsidian Markdown 參考

Obsidian 風味 Markdown 完整參考指南。在建立和編輯筆記時參考此 skill。

## 基本格式
- `**粗體**`, `*斜體*`, `~~刪除線~~`, `==螢光標記==`
- `> 引用`, `> [!callout]`
- 列表: `-`, `1.`, `- [ ]` 任務

## 內部連結 (Wikilinks)
- `[[筆記名稱]]` — 連結到筆記
- `[[筆記名稱|顯示文字]]` — 自訂顯示文字
- `[[筆記名稱#標題]]` — 連結到特定標題
- `[[筆記名稱#^block-id]]` — 連結到特定區塊

## 嵌入
- `![[筆記名稱]]` — 嵌入整篇筆記
- `![[圖片.png]]` — 嵌入圖片
- `![[音檔.mp3]]` — 嵌入音檔
- `![[檔案.pdf]]` — 嵌入 PDF
- `![[筆記名稱#標題]]` — 嵌入特定段落

## Callouts (提示框)
```
> [!note] 標題
> 內容

> [!tip] 提示
> [!warning] 警告
> [!danger] 危險
> [!info] 資訊
> [!question] 問題
> [!example] 範例
> [!quote] 引用
> [!bug] Bug
> [!success] 成功
> [!failure] 失敗
> [!abstract] 摘要
```

可折疊: `> [!note]+` (預設展開) 或 `> [!note]-` (預設摺疊)

## 程式碼區塊
````
```language
code
```
````

## 表格
```
| 欄位 1 | 欄位 2 |
|--------|--------|
| 值 1   | 值 2   |
```

## LaTeX 數學
- 行內: `$E = mc^2$`
- 區塊: `$$\sum_{i=1}^{n} x_i$$`

## Mermaid 圖表
````
```mermaid
graph TD
    A --> B
```
````

## Frontmatter (Properties)
```yaml
---
key: value
tags: [tag1, tag2]
---
```

## 標籤
- `#標籤名稱`
- 支援巢狀: `#父標籤/子標籤`
