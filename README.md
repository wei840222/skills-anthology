# Skills-Anthology

整理 GitHub 上實用的 AI Agent Skill 精選集，全部以 Git Submodule 統一管理。

## 使用方式

```bash
# 初次 clone
git clone --recurse-submodules https://github.com/wei840222/skills-anthology.git

# 更新所有 submodule 到最新
git submodule update --remote --merge

# 驗證 README.md 技能路徑與目標目錄軟連結是否有效 (建議每次更新 submodule 後執行)
./sync.py --check

# 同步 / 建立技能軟連結 (互動式工具)
./sync.py

# 亦可直接在參數中指定目標資料夾 (免去互動詢問)
./sync.py ~/.openclaw/external-skills
```

### 🔗 技能軟連結工具 (`sync.py`)

使用 `./sync.py` 互動工具，自動讀取 `README.md` 中的技能目錄並建立軟連結：

1. **設定目標資料夾**：可直接在參數中傳入（如 `./sync.py ~/.openclaw/external-skills`），或於執行時輸入自訂/預設目錄（`~/.openclaw/external-skills`）。
2. **選擇同步模式**：
   - **全部同步**：一次建立所有技能的軟連結。
   - **互動式勾選清單**：支援終端互動 TUI，使用 `↑` / `↓`（或 `j` / `k`）移動、`Space 空白鍵` 自由勾選/取消、`a` 全選/全取消、`i` 反向選取、`Enter` 確認同步。
3. **快捷參數**：
   - `./sync.py -a`：直接全部同步（略過詢問）。
   - `./sync.py -i`：直接開啟空白鍵勾選清單。
   - `./sync.py -c` / `--check`：只讀驗證 `README.md` 所有技能路徑是否存在且含 `SKILL.md`，並檢查目標目錄是否有指向本 repo 的失效或過期軟連結（異常時回傳 exit code `1`）。


## Skills 列表 (共 54 個精選項目)

### 🛠 工程與開發

| Skill | 技能路徑 | 說明 |
|-------|----------|------|
| [agent-skills](https://github.com/addyosmani/agent-skills) | `agent-skills/skills` | Addy Osmani 的 26 個生產級工程技能，涵蓋完整開發生命週期（spec/plan/build/test/review/ship）與無障礙工程 |
| [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | `andrej-karpathy-skills/skills/karpathy-guidelines` | 源自 Andrej Karpathy 對 LLM 編程缺陷觀察的行為準則 —— 著重編碼前思考、極簡主義（Simplicity First）與精準修改（Surgical Changes） |
| [claude-skills](https://github.com/anthropics/skills) | `claude-skills/skills` | Anthropic 官方 Claude 技能庫 —— 包含文件處理（docx/pdf/pptx/xlsx）、MCP Builder、Web Artifacts、前端設計與測試等 19 個官方生產級技能 |
| [cx](https://github.com/ind-igo/cx) | `cx/skills/cx` | 語意程式碼導航工具 —— 透過概覽、符號定義與參照追蹤探索大型程式碼庫，節省 Token 並加速架構理解 |
| [elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | `elephant-goldfish-model/skills` | Google 的軟體設計與審查技能集，涵蓋需求探索、規格起草、獨立審查與文件落差檢查。上游建議安裝完整 EGM 外掛，以載入審查提示與文件標準 |
| [fabricioctelles-skills](https://github.com/fabricioctelles/skills) | `fabricioctelles-skills/skills` | 23 套跨領域生產級技能合集 —— 涵蓋工程工作流（`pstack-skill`、`loop-architect`、`ralph-loop-kiro-specs`）、資安與評測（含 TypeSafe Jev 整合）、DevOps（Cloudflare/Coolify/Astro）、設計系統與內容最佳化（GEO/SEO/去 AI 味） |
| [go-modern-guidelines](https://github.com/JetBrains/go-modern-guidelines) | `go-modern-guidelines/plugin/skills/use-modern-go` | JetBrains 官方現代 Go 語言指南技能 —— 根據專案 Go 版本引導 Agent 撰寫符合 Go 1.0~1.27 最新慣用語法與標準庫特性的現代化程式碼 |
| [mattpocock-skills](https://github.com/mattpocock/skills) | `mattpocock-skills/skills` | Matt Pocock 的「Skills For Real Engineers」—— 可組合的小型技能（grill-me、TDD、domain modeling、code review、wayfinder） |
| [ponytail](https://github.com/DietrichGebert/ponytail) | `ponytail/skills` | 懶惰資深工程師技能 —— 少寫 ~54% 程式碼，保留所有安全防護，使用 YAGNI 階梯（native > stdlib > dep > one line > minimum） |
| [pstack](https://github.com/cursor/plugins/tree/main/pstack) | `cursor-plugins/pstack/skills` | Lauren Tan (poteto) 的嚴謹工程技能集 —— 以 `poteto-mode`（含 23 種 playbook）、25 項工程原則與多模型協作工作流（architect/arena/swarm/interrogate/unslop/TDD）驅動少寫但高品質、可平行驗證的程式碼 |
| [security-audit-skill](https://github.com/cloudflare/security-audit-skill) | `security-audit-skill/skills/security-audit` | Cloudflare 官方多階段資安審計技能 —— 為程式碼庫、API 與服務執行獨立可驗證、機器可讀的漏洞審查與安全防護評估 |
| [strix](https://github.com/usestrix/strix) | `strix/skills` | 開源 AI 滲透測試與漏洞防禦技能庫 —— 涵蓋 Web/API 滲透測試、OWASP Top 10 驗證、CI 安全掃描與程式碼漏洞自動修復等 9 個專業資安技能 |
| [superpowers](https://github.com/obra/superpowers) | `superpowers/skills` | Prime Radiant 的 AI Agent 完整開發方法論 —— 包含 TDD、系統化排錯、腦力激盪、計畫撰寫與子 Agent 驅動開發等 14 個技能 |
| [typesafe-ai](https://github.com/typesafe-ai/skills) | `typesafe-ai/skills/typesafe-ai` | TypeSafe 官方技能 —— 將 System One 模型（如 Jev）轉化為型別化決策與機率原語，用於路由、排名、擷取與結構化驗證 |
| [vercel-agent-skills](https://github.com/vercel-labs/agent-skills) | `vercel-agent-skills/skills` | Vercel 官方 AI Coding 技能庫 —— 涵蓋 React/Next.js 最佳實踐、Vercel 部署與效能/成本最佳化、Web 設計與無障礙稽核等技能 |

### 🎨 設計與圖表

| Skill | 技能路徑 | 說明 |
|-------|----------|------|
| [architecture-diagram-generator](https://github.com/Cocoon-AI/architecture-diagram-generator) | `architecture-diagram-generator/architecture-diagram` | 將自然語言架構描述轉為暗色主題 HTML 圖表，支援 PNG/PDF 匯出 |
| [archify](https://github.com/tt-a1i/archify) | `archify/archify` | 將任何想法、計畫或程式碼庫轉為美觀的互動式圖表 —— 支援 Claude Code、Codex 等 Agent，透過自然語言生成可點選探索的架構圖 |
| [portrait-prompting](https://github.com/iiimabbie/skills/tree/main/portrait-prompting) | `iiimabbie-skills/portrait-prompting` | 人物生圖 prompt —— 換臉套裝、角色自拍與形象表，臉不跑掉的四步檢查 |
| [diagram-design](https://github.com/cathrynlavery/diagram-design) | `diagram-design/skills/diagram-design` | 編輯級品質圖表（27 種類型），讀取你的網站來適配品牌風格 |
| [huashu-design](https://github.com/alchaincyf/huashu-design) | `huashu-design` | 一句話出設計 —— iOS 原型、HTML 簡報、動態圖形、資訊圖表、可編輯 PPTX |
| [huashu-md-html](https://github.com/alchaincyf/huashu-md-html) | `huashu-md-html` | 花叔多向文件流水線 —— 支援任意檔案（PDF/DOCX/PPTX/XLSX/URL）與 Markdown/HTML/出版級 DOCX 無損互轉與視覺設計 |
| [impeccable](https://github.com/pbakaus/impeccable) | `impeccable/.agents/skills/impeccable` | 專為 AI 設計的設計語言系統 —— 提供現代化 UI/UX 審美規則、視覺階層、留白與調色盤指引，大幅提升 Agent 前端設計品質 |
| [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `ui-ux-pro-max-skill/.claude/skills` | 跨平台專業 UI/UX 設計智慧技能 —— 內建 79 種 UI 風格、192 種產品調色盤、設計系統生成器與無障礙/動效規範 |

### 🧠 思考與方法論

| Skill | 技能路徑 | 說明 |
|-------|----------|------|
| [buddhist-method](https://github.com/nai0om/buddhist-method) | `buddhist-method` | 六大佛教認知與決策原則轉化為 Agent 工作準則 —— 防範幻覺、根因分析（Yoniso Manasikāra）、捨棄錯誤草稿（無我）、真實修復而非規避（斷除）與抗壓沉著（捨心） |
| [fable-method](https://github.com/Sahir619/fable-method) | `fable-method/skills` | Think/act/prove 工作流，源自 Claude Fable 5，含對抗性評估與 fable-judge 驗證器 |
| [nuwa-skill](https://github.com/alchaincyf/nuwa-skill) | `nuwa-skill` | 將任何人的思維模型（Jobs、Musk、Munger、Feynman、Naval、PG 等）提煉為 agent 技能 |
| [prompt-engineering-expert](https://github.com/TomsTools11/prompt-engineering-expert) | `prompt-engineering-expert` | 完整的 prompt 工程技能：分析、生成、自訂指令、進階技巧、排錯與評估框架 |
| [skills-for-humanity](https://github.com/human-avatar/skills-for-humanity) | `skills-for-humanity/skills` | 歷史上嚴謹思想家的結構化思維方法層（s4h）—— 涵蓋 5 大集群、34 個領域、200+ 個思考與決策方法（邏輯、博弈論、決策、逆向思維、認知負荷、系統思考等） |

### 🤖 Agent 最佳化

| Skill | 技能路徑 | 說明 |
|-------|----------|------|
| [caveman](https://github.com/JuliusBrussee/caveman) | `caveman/skills` | 讓 AI 用原始人方式說話 —— 同樣的答案，減少 ~65% output tokens |
| [darwin-skill](https://github.com/alchaincyf/darwin-skill) | `darwin-skill` | 自主實驗迴圈最佳化 agent 技能，含 9 維評分、棘輪機制與 human-in-the-loop |
| [empathy](https://github.com/danielroe/empathy) | `empathy` | AI Agent 與人類溝通行為規範 —— 規範 PR/Issue/審查回覆與對話原則（誠實揭露身分、不偽裝人類、杜絕虛假經驗與無法兌現的承諾） |
| [freud-skill](https://github.com/alchaincyf/freud-skill) | `freud-skill` | 弗洛伊德 AI 認知調優系統 —— 給 AI 做心理分析與認知治療，解決 Identity 衝突與 Prompt/Skill 深層毛病 |
| [hermes-agent-skills](https://github.com/NousResearch/hermes-agent/tree/main/skills) | `hermes-agent/skills` | Nous Research 的 Hermes Agent 內建技能集，涵蓋軟體開發、DevOps、研究與生產力工具 |
| [hermes-agent-optional-skills](https://github.com/NousResearch/hermes-agent/tree/main/optional-skills) | `hermes-agent/optional-skills` | Hermes Agent 可依需求選用的擴充技能集，涵蓋 MCP、資料科學、機器學習維運與智慧家庭 |
| [hindsight-skills](https://github.com/vectorize-io/hindsight-skills) | `hindsight-skills/skills` | Hindsight 官方 AI Agent 長期記憶技能 —— 提供記憶架構規劃（architect）、完整參考文件與升級工具，賦予 Agent 跨 Session 事實擷取、實體圖譜與心智模型建構能力 |
| [i-have-adhd](https://github.com/ayghri/i-have-adhd) | `i-have-adhd/skills/i-have-adhd` | ADHD 友善的 Agent 輸出規範 —— 抑制客套廢話（No 'Hope this helps!'），行動優先、步驟編號、精確時間預估與聚焦單一明確下一步 |
| [nopua](https://github.com/wuji-labs/nopua) | `nopua` | 反 PUA 技能 —— 以信任取代恐懼驅動，benchmark 顯示比無技能多找 +104% 隱藏 bug |
| [pua](https://github.com/tanweai/pua) | `pua/skills` | 用企業 PUA/PIP 話術（14 種風格：阿里、字節、Netflix、Musk、Jobs 等）逼迫 AI 窮盡所有方案 |
| [read-the-room](https://github.com/iiimabbie/skills/tree/main/read-the-room) | `iiimabbie-skills/read-the-room` | 讀空氣 —— 捕捉標點冷熱、言外之意與場合，再決定語氣長度或安靜 |

### 📚 知識管理

| Skill | 技能路徑 | 說明 |
|-------|----------|------|
| [anysearch-skill](https://github.com/anysearch-ai/anysearch-skill) | `anysearch-skill` | 統一即時搜尋引擎技能 —— 支援通用網路搜尋、垂直領域搜尋、平行批次搜尋與完整網頁內容擷取 |
| [book-to-skill](https://github.com/virgiliojr94/book-to-skill) | `book-to-skill` | 將技術書籍（PDF/EPUB/DOCX）轉為 on-demand agent 技能，節省 24–51× tokens |
| [graphify](https://github.com/Graphify-Labs/graphify) | `graphify/graphify` | 將程式碼庫、文件、SQL 與配置轉化為可查詢的知識圖譜 —— 本地確定性 AST 解析、每條邊緣皆具語意說明、無須向量資料庫，降低 Agent 達 80% Token 消耗 |
| [last30days-skill](https://github.com/mvanhorn/last30days-skill) | `last30days-skill/skills/last30days` | 多平台近 30 天社群即時研究引擎 —— 並行檢索 Reddit、HN、Polymarket、GitHub、YouTube（yt-dlp）、X 等並以真實互動熱度排序彙整，支援宿主原生搜尋（`LAST30DAYS_NATIVE_SEARCH=1`） |
| [llm-wiki-skill](https://github.com/lewislulu/llm-wiki-skill) | `llm-wiki-skill/llm-wiki` | 建立與維護 Karpathy 風格的 LLM Markdown 知識庫（編譯原始資料、語意交叉連結、健康檢查與 Obsidian/Web 審計反饋） |
| [obsidian-skills](https://github.com/kepano/obsidian-skills) | `obsidian-skills/plugins/obsidian/skills` | kepano 的 Obsidian agent 技能：obsidian-markdown、obsidian-bases、json-canvas、obsidian-cli、obsidian-headless、defuddle、knap |
| [qmd](https://github.com/wei840222/qmd) | `qmd/skills/qmd` | 本地 Markdown 知識庫、文件與筆記搜尋引擎 —— 透過 BM25、中文斷詞與 AST 切塊進行檢索與 MCP 整合 |
| [treemd](https://github.com/Epistates/treemd) | `treemd/skills/treemd` | 樹狀結構 Markdown 文件分析與導航 CLI —— 支援結構導航、TQL 查詢與章節擷取，避免載入過多文件至 Context |

### 🌐 領域專用

| Skill | 技能路徑 | 說明 |
|-------|----------|------|
| [alpaca-skills](https://github.com/alpacahq/alpaca-skills) | `alpaca-skills/skills` | Alpaca 官方 Trading API 與 Broker API 技能庫 —— 涵蓋歷史回測、模擬與選擇權交易、帳戶開戶（KYC）、資金調撥、代客下單、行情與 SSE 事件等 16 個技能 |
| [emo](https://github.com/wei840222/emo) | `emo/skills/emo` | Emoji 情緒分析 CLI 工具 —— 計算情緒加權分數、情緒強度、極性衝突與時間軸情緒演進 |
| [humanizer](https://github.com/blader/humanizer) | `humanizer` | 去除 AI 生成寫作痕跡技能 —— 偵測並移除過度對稱、說教語氣、套話與 AI 慣用句型，讓輸出更自然擬真 |
| [kubernetes-skill](https://github.com/LukasNiessen/kubernetes-skill) | `kubernetes-skill` | 生產級 Kubernetes 技能，以 failure-mode-first 工作流防止幻覺 |
| [sepia](https://github.com/Nanako0129/sepia) | `sepia/skills` | 基於 StoryScope 的去 AI 味寫作技能 —— 支援虛構故事敘事架構修復與專業散文（PR/Issue/公告/復盤）領域規則，包含 write、review、refactor、recreate 四種操作 |
| [speak-human-tw](https://github.com/Raymondhou0917/speak-human-tw) | `speak-human-tw` | 繁體中文（台灣）去 AI 味改寫器 —— 偵測 35+ AI 寫作模式，修正中國用法，改寫成人類語氣 |
| [steam-freebies](https://github.com/iiimabbie/skills/tree/main/steam-freebies) | `iiimabbie-skills/steam-freebies` | Steam 限免序號與歷史低價掃描 —— 每天跑一次，有新的整理一批公告 |
