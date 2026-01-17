# testskill

## 專案描述
這是一個測試 GitHub Skills 的 .NET 8.0 控制台應用程式專案，主要用於驗證 SKILL.md 指導規範的運作。

## 技術棧
- **.NET 8.0** - 執行環境
- **C#** - 程式語言
- 啟用 Implicit Usings 和 Nullable 特性
- **GitHub Skills** - 專案文件指導規範

## 專案結構
```
testskill/
├── Program.cs                                    # 主程式入口
├── testskill.csproj                            # 專案配置檔
├── README.md                                   # 本說明檔案
├── .github/
│   └── skills/
│       └── hello-skill/
│           └── SKILL.md                        # 專案指導規範
└── obj/                                        # 編譯輸出目錄
```

## SKILL.md 說明

這個專案的核心是 [.github/skills/hello-skill/SKILL.md](.github/skills/hello-skill/SKILL.md)，它定義了一套品質控制指南：

### 觸發條件
- 當使用者請你「說明專案」
- 當使用者請你「介紹這個 repo」
- 當使用者詢問「這個專案在做什麼」

### 回覆格式要求
必須採用以下三段式結構回覆：
1. **專案用途** — 1–2 句簡明扼要說明
2. **專案目前狀態** — 推測的部分需標示「推測」
3. **建議下一步** — 最多 3 點建議

### 嚴格約束
- ❌ 不可捏造不存在的功能
- ❌ 不可假設未驗證的資訊
- ✓ 資訊不足時必須明確說明

## 如何運行

### 前置需求
- 安裝 [.NET 8.0 SDK](https://dotnet.microsoft.com/download)

### 執行步驟
```bash
# 進入專案目錄
cd testskill

# 執行應用程式
dotnet run

# 或編譯後執行
dotnet build
dotnet bin/Debug/net8.0/testskill.exe
```

## 目前功能
- 輸出 "Hello, World!" 訊息
- 驗證 SKILL.md 指導規範的執行

## 測試要點
- 驗證詢問「這個專案在做什麼」時，AI 是否按照 SKILL.md 格式回覆
- 確保回覆內容遵循嚴謹性約束（不捏造功能、明確說明推測）
- 驗證建議下一步的品質（最多 3 點、具體可行）

## 後續開發
- [ ] 確定專案需求與業務邏輯
- [ ] 實現核心功能
- [ ] 新增單元測試

---
*最後更新: 2026年1月17日*
