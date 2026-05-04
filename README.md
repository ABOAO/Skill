# Skill Collection

我的 Claude / Codex Agent Skill 收藏，每個資料夾都是一個獨立 Skill，含 `SKILL.md` 與相關 scripts／references。

## 📦 Skill 列表

### 自製
| Skill | 用途 | 觸發時機 |
|---|---|---|
| [hatch-pet](hatch-pet/) | 製作 Codex 相容的動畫寵物 spritesheet（8x9 atlas、QA、打包） | 「孵一隻 Codex pet」「做自訂寵物」 |

### 文件處理（Office / PDF）
| Skill | 用途 | 觸發時機 |
|---|---|---|
| [pdf](pdf/) | 讀取／合併／分割／浮水印／填表單／OCR PDF | 任何 `.pdf` 操作 |
| [docx](docx/) | 建立／編輯 Word 文件，含目錄、頁碼、追蹤修訂 | 「Word 文件」「.docx」「報告」「letter」 |
| [pptx](pptx/) | 建立／讀取／編輯 PowerPoint 簡報 | 「slides」「deck」「presentation」「.pptx」 |
| [xlsx](xlsx/) | 讀寫 Excel／CSV／TSV，公式、圖表、清資料 | `.xlsx` `.xlsm` `.csv` `.tsv` 為主要輸入或輸出時 |

### 開發
| Skill | 用途 | 觸發時機 |
|---|---|---|
| [skill-creator](skill-creator/) | 建立／優化／評測 Skill | 「建一個新 skill」「改進 skill」「跑 eval」 |
| [mcp-builder](mcp-builder/) | 建立 MCP server（Python FastMCP / TS SDK） | 「做 MCP server」「整合外部 API 成 MCP」 |
| [claude-api](claude-api/) | Claude API / Anthropic SDK 開發、prompt caching、模型遷移 | 程式碼 import `anthropic` / `@anthropic-ai/sdk` |
| [webapp-testing](webapp-testing/) | 用 Playwright 測試本地 web app、截圖、看 console log | 測試／除錯本地前端 |

### 寫作
| Skill | 用途 | 觸發時機 |
|---|---|---|
| [doc-coauthoring](doc-coauthoring/) | 結構化寫技術文件、提案、規格 | 「寫文件」「寫 spec」「寫 proposal」 |

## 🔧 安裝方式

把整個 skill 資料夾放到 Claude Code 或 Codex 的 skills 目錄：

```bash
# Claude Code
cp -R <skill-name> ~/.claude/skills/

# Codex
cp -R <skill-name> ${CODEX_HOME:-$HOME/.codex}/skills/
```

或用 symlink 連到本專案：

```bash
ln -s "$PWD/<skill-name>" ~/.claude/skills/<skill-name>
```

## ⚠️ 系統依賴

- **docx / pptx / xlsx**：需要 LibreOffice
  ```bash
  brew install --cask libreoffice
  ```
- **pdf**：需要 Python 套件，依各 script 的 import 安裝
- **webapp-testing**：需要 Playwright
  ```bash
  pip install playwright && playwright install
  ```
- **hatch-pet**：依賴 `$imagegen` system skill（Codex 環境）

## 🛡️ 來源

除 `hatch-pet` 外，其他 9 個 skill 來自 [anthropics/skills](https://github.com/anthropics/skills) 官方 repo，已做基本資安檢查（無可疑網路呼叫、無 eval／pickle、無混淆程式碼、無隱藏檔）。

## 📄 License

各 skill 內的 `LICENSE.txt` 為準。
