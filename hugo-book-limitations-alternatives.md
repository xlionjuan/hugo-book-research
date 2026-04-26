# Hugo Book 主題限制與替代方案研究

## 一、Hugo Book 主題限制

### 1.1 核心限制

| 限制項目 | 說明 |
|---------|------|
| **無內建 Backlinks** | Hugo 本身不支援反向連結功能，hugo-book 也未提供此功能。用戶需自行透過自訂 partial 或外部工具（如 hugo-obsidian）實現。|
| **無 Wiki-Links 語法** | 不支援 `[[頁面名稱]]` 或 `[[頁面名稱|顯示文字]]` 這類 Obsidian 風格的 wiki-link 語法。|
| **非真正 Wiki** | Hugo 是靜態網站生成器，無動態伺服器端元件，無法線上編輯頁面。適合單一作者或文件用途。|
| **部落格功能有限** | 官方明確表示：「A blog is not a primary usecase of this theme, so it has only minimal features.」|
| **實驗性功能風險** | `BookPortableLinks` 為實驗性功能，可能被移除或變更。|

### 1.2 已知議題 (22 open issues)

- **相容性警告**: Hugo 0.156+ 有 deprecations 警告 (#806)
- **多語言搜索問題**:  多語言網站會產生過多搜索索引文件 (#745)
- **列印功能有限**:  print.html 尚未優化 (#764)
- **Shortcode 巢狀問題**: hint shortcodes 無法在 steps shortcode 內運作 (#800)

### 1.3 未來 Breaking Changes

維護者在 Issue #748 (2025-08-03) 宣布即將到來的重大變更：
- 將移除自訂字體 (Roboto)，改用系統字體
- 檔案結構重組
- 部分設定格式變更 (如 `BookCommitPath`/`BookEditPath`)
- 將破壞向後相容性

---

## 二、為何需要替代方案？

1. **Wiki 風格功能缺口** - Backlinks、Wiki-Links 是知識管理/數位花園的核心需求
2. **維護活躍度** - 最後更新 2026-03-16，breaking changes 即將到來
3. **Hugo 本身限制** - 靜態生成器不適合多人協作編輯

---

## 三、替代主題推薦

### 3.1 Obsidian 友好型主題

| 主題 | GitHub Stars | 特色 |
|------|-------------|------|
| **Amethyst** | 163 | 基於 hugo-book + Quartz，支援 backlinks、graph view、callouts、LaTeX。需要 hugo-obsidian 工具。|
| **Grdn** | - | 專為發布 Obsidian vault 設計，保留 wiki-links 和雙向連結。|
| **Zahi** | 24 | 阿拉伯語 RTL 主題，內建 wiki-links、知識圖譜、backlinks、series 支援。|

### 3.2 通用文件型主題

| 主題 | 特色 |
|------|------|
| **Hugo Relearn** | 支援 50K+ 頁面大規模站點，社群活躍，功能豐富 |
| **Hextra** | 現代化、響應式、 batteries-included |
| **Hugo-Doks** | 文件导向，SEO 優化 |

### 3.3 自定義 Backlinks 方案

若堅持使用 hugo-book，可參考以下資源手動實現 backlinks：

- **garrido.io** (Gabriel Garrido): 提供 `inbound-links.html` partial 模板，掃描所有頁面並匹配 `ref`/`relref`  shortcode。
- **Medium (Gabrielle Earnshaw)**: 使用 front-matter 變數手動維護連結關係。
- **hugo-obsidian 工具**: 由 Quartz 團隊維護，可將 Obsidian vault 轉換為 Hugo 相容格式。

---

## 四、架構建議

```
Obsidian (本地編輯)
    │
    ▼ (hugo-obsidian 轉換)
Hugo 靜態站點
    │
    ▼
主題選擇:
├─ Amethyst ──► 完整 Obsidian 體驗
├─ Hugo Book ──► 需自訂 backlinks (garrido.io 方案)
└─ Hugo Relearn ──► 大規模文件用途
```

---

## 五、結論

| 需求場景 | 推薦選擇 |
|---------|---------|
| 完全復刻 Obsidian 體驗 | **Amethyst** + hugo-obsidian |
| 只需簡單文件/書籍功能 | **Hugo Book** (現有方案，可接受) |
| 大規模 Wiki/文件庫 | **Hugo Relearn** |
| 需保留 Wiki-Links 但不想用外部工具 | **Zahi** 或 自訂 Goldmark 擴展 |

---

## 六、參考資源

- Hugo Book 主題: https://github.com/alex-shpak/hugo-book
- Amethyst 主題: https://github.com/64bitpandas/amethyst
- Hugo Backlinks 實現: https://garrido.io/notes/hugo-backlinks/
- Hugo Discurse (Wiki 討論): https://discourse.gohugo.io/t/is-hugo-good-for-making-a-wiki/52374
- Hugo-obsidian 工具: https://github.com/jackyzha0/hugo-obsidian
