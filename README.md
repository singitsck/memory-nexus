# 🧠 Memory Nexus

> 你的 AI 記憶樞紐 — 視覺化記憶管理系統

![Version](https://img.shields.io/badge/version-2.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## ✨ 功能特色

- 🌐 **Vector Search** — 向量化相似記憶搜索
- 🔗 **記憶關聯導航** — 發現記憶之間的關聯
- 📅 **時間範圍篩選** — 快速找到特定時期的記憶
- 📊 **雙視圖模式** — 2D 統計視圖 + 3D 球體探索
- 🎨 **賽博朋克風格** — 現代化深色主題 UI

## 🚀 快速開始

### 1. 克隆項目
```bash
git clone https://github.com/YOUR_USERNAME/memory-nexus.git
cd memory-nexus
```

### 2. 設定 API Key
在瀏覽器中打開 `memory-nexus-v2.html`，或在代碼中設定：
```javascript
APP.config.minimaxApiKey = 'YOUR_MINIMAX_API_KEY';
```

### 3. 打開應用
```bash
# 使用 Python 啟動本地服務器
python3 -m http.server 8889

# 或直接用瀏覽器打開 HTML 文件
open memory-nexus-v2.html
```

然後訪問 http://localhost:8889/memory-nexus-v2.html

## 🔧 技術棧

- **前端框架：** Tailwind CSS (CDN)
- **3D 引擎：** Three.js r128
- **字體：** JetBrains Mono + Inter + Noto Sans TC
- **API：** MiniMax Embedding API

## 📖 使用指南

### Scope（作用域）
| Scope | 說明 |
|-------|------|
| agent:main | 主對話 session |
| agent:groupbot | 群組機器人 |
| agent:roxy | 洛琪希 |
| frontend-agent | 前端開發 agent |
| backend-agent | 後端開發 agent |

### Category（分類）
| Category | 說明 |
|----------|------|
| fact | 客觀事實 |
| decision | 決策原則 |
| reflection | 反思學習 |
| entity | 實體知識 |
| preference | 用戶偏好 |
| other | 其他 |

## 🎨 界面預覽

[截圖待添加]

## 📝 開發者備註

- API Key 安全性：請勿將真實 API Key 提交到 GitHub
- 數據存儲：目前使用 Mock Data，生產環境應接入真實後端
- Vector Search：需要 MiniMax Token Plan 等級或以上

## 🤝 貢獻

歡迎提交 Issue 和 Pull Request！

## 📄 License

MIT License
