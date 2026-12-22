# lean-project-docs

**中文** | [English](#english)

lean-project-docs 是一個 Claude 技能(skill)，讓專案文件保持精簡：共用文件依專案大小 1 到 3 份、日期和負責人只寫在一個地方、依讀者分檔，日期異動時有檢查清單可以照著改。

改一個日期，要改五個地方？專案做久了，文件常常越開越多，同一個日期、負責人、待辦重複寫在好幾份裡，改一次就要找好幾個地方。這個技能一開始就避免這件事：日期只寫在規劃文件一處，真的必須重複的地方列進日期異動檢查清單。改日期就變成改一處，再照清單逐項改。

## 影片說明(約 2 分鐘，中文語音、中英字幕)

https://github.com/user-attachments/assets/36ca0f5c-5efe-4b36-a3ca-146f653328d8

看不到播放器時，可以[開啟影片檔](docs/video/lean-project-docs-zh.mp4)。影片語音由 [ElevenLabs](https://elevenlabs.io) 生成，音色為 Yu。MIT 授權不包含影片中的語音。

## 會建立哪些文件

共用文件依專案大小 1 到 3 份：

| 份數 | 適用情況 | 檔案 |
| --- | --- | --- |
| 1 份 | 小專案，一個人做或只有一種讀者 | `<專案>.md` |
| 2 份 | 有時程，負責人不只一位 | `<專案>-plan.md`(需求寫在這裡)＋ `<專案>-tracking.md` |
| 3 份 | 需求要單獨給開發者或廠商 | `<專案>-plan.md` ＋ `<專案>-spec.md` ＋ `<專案>-tracking.md` |

2 份或 3 份時，每份文件的內容：

| 檔案 | 讀者 | 唯一來源 |
| --- | --- | --- |
| `<專案>-plan.md`(規劃) | 主管、內部 | 所有日期和負責人；沒有 spec 時也包含需求 |
| `<專案>-spec.md`(需求說明書) | 開發者(可含外部廠商) | 需求和驗收標準 |
| `<專案>-tracking.md`(追蹤與驗收) | 內部執行者 | 進度、觀察、驗收結果 |

另外有一份私人筆記 `MOC-<專案>.md`：你自己的筆記入口，放文件表(含文件之間的依賴關係)、日期異動檢查清單、私人筆記。MOC 不分享，也不算在 1 到 3 份裡。

六條規則：

1. **單一來源：** 日期、負責人只寫在規劃文件，其他文件寫「見規劃 X.X」。
2. **依讀者分檔：** 每份文件第一行寫「閱覽對象：…」，給外部的文件不提內部安排。
3. **待辦不進文件：** 要有人動作的事放任務清單，文件只留觀察和決定。
4. **修訂紀錄一行一版：** 只寫改了哪個決定。
5. **開新檔前先問：** 新內容先放進現有的共用文件。
6. **空章節不列：** 沒內容的標題不先預留。

日期、負責人或需求異動時，分四步處理：

1. **先列影響範圍：** 從 MOC 的依賴關係找出會影響哪些檔案和段落，你確認後才改。
2. **先改唯一來源：** 日期和負責人改規劃，需求改需求說明書。
3. **一次同步修改：** 在同一個對話改完相關文件，只讀有關的檔案。
4. **最後交叉驗證：** 檢查日期、版本、欄位、功能名稱和引用是否一致。

任務狀態只記在任務清單(試算表、issue 系統)，文件不寫狀態欄。Claude 要改檔案、匯出 PDF、同步到共用磁碟前，會先問你。

## 和 product-management 外掛的差別

Claude 的 product-management 外掛負責寫單份文件的內容，例如需求說明、roadmap、狀態更新。lean-project-docs 管的是文件和文件之間的關係。兩個可以一起用：外掛寫內容，lean-project-docs 讓文件之間不打架。

| | product-management 外掛 | lean-project-docs |
| --- | --- | --- |
| 重點 | 單份文件的內容(需求、roadmap、狀態更新) | 文件之間的關係 |
| 日期和負責人 | 每份文件各寫各的 | 只寫在規劃文件 |
| 日期改了 | 自己逐份改 | 有檢查清單列出所有要改的地方 |
| 不同讀者 | 每則訊息寫一個版本 | 分成不同檔案，外部看不到內部備註 |
| 文件數量 | 每次要求就多一份 | 共用文件 1 到 3 份，另加自己的 MOC |

## 安裝

**Claude Code：macOS / Linux**

所有專案都能用：

```bash
git clone https://github.com/rachelprtsai/lean-project-docs.git
mkdir -p ~/.claude/skills
cp -r lean-project-docs/lean-project-docs ~/.claude/skills/
```

只給某個專案用(在該專案資料夾內執行)：

```bash
git clone https://github.com/rachelprtsai/lean-project-docs.git /tmp/lean-project-docs
mkdir -p .claude/skills
cp -r /tmp/lean-project-docs/lean-project-docs .claude/skills/
```

**Claude Code：Windows(PowerShell)**

所有專案都能用：

```powershell
git clone https://github.com/rachelprtsai/lean-project-docs.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force lean-project-docs\lean-project-docs "$HOME\.claude\skills\"
```

只給某個專案用(在該專案資料夾內執行)：

```powershell
git clone https://github.com/rachelprtsai/lean-project-docs.git "$env:TEMP\lean-project-docs"
New-Item -ItemType Directory -Force ".claude\skills" | Out-Null
Copy-Item -Recurse -Force "$env:TEMP\lean-project-docs\lean-project-docs" ".claude\skills\"
```

複製完應該會看到 `~/.claude/skills/lean-project-docs/SKILL.md`(或專案內的 `.claude/skills/lean-project-docs/SKILL.md`)。開一個新的 Claude Code 對話就會載入。

**Claude 網頁版／App(claude.ai)**

1. 到 [最新 release](https://github.com/rachelprtsai/lean-project-docs/releases/latest) 下載 `lean-project-docs.zip`。
2. 在 Claude 開啟 **設定 > 功能(Capabilities)> 技能(Skills)**，把 zip 上傳為自訂技能。

## 使用方式

開新專案或整理專案文件時，Claude 會自動用這個技能。也可以直接點名：

```text
用 lean-project-docs 幫「官網改版」專案建立文件骨架。
```

```text
上線日從 3/15 改到 3/29，用 lean-project-docs 幫我把提到這個日期的文件都改好。
```

**用哪個模型？** 難度來自文件之間的依賴關係，不是檔案數量。10 份左右互相關聯的 Markdown，先用 Sonnet 就好。遇到架構重整、需求矛盾或大幅改變設計，再用 Opus 分析，由 Sonnet 執行。

## 範例

範例專案在 [`examples/website-redesign/`](examples/website-redesign/)，照技能的規則寫成 3 份共用文件，加上一份不分享的 MOC。

## 授權

MIT，見 [LICENSE](LICENSE)。

---

## English

[中文](#lean-project-docs) | **English**

A Claude skill that keeps project documentation lean: one to three shared files depending on project size, one source of truth for dates and owners, documents split by audience, and a checklist for date changes.

Changed one date and had to fix it in five places? Projects tend to pile up overlapping documents that repeat the same dates, owners and to-dos, so every change has to be patched in many places. This skill prevents that from the start: each date is written once, in the plan, and any copy you can't avoid goes on a date-change checklist. A date change becomes one edit plus a known list.

### Video (about 2 minutes, Chinese narration, Chinese and English subtitles)

https://github.com/user-attachments/assets/36ca0f5c-5efe-4b36-a3ca-146f653328d8

If the player does not show, [open the video file](docs/video/lean-project-docs-zh.mp4). Narration generated with [ElevenLabs](https://elevenlabs.io), voice: Yu. The MIT License does not cover the narration audio.

### What it sets up

One to three shared files, depending on project size:

| Shared files | Use when | Files |
| --- | --- | --- |
| 1 | Small project, one person or one audience | `<project>.md` |
| 2 | Has a schedule and several owners | `<project>-plan.md` (requirements included) + `<project>-tracking.md` |
| 3 | Developers or vendors need the requirements on their own | `<project>-plan.md` + `<project>-spec.md` + `<project>-tracking.md` |

What each shared file holds when there are two or three:

| File | Audience | Single source of truth for |
| --- | --- | --- |
| `<project>-plan.md` | Management, internal team | All dates and owners; requirements too when there is no spec |
| `<project>-spec.md` | Developers (may include vendors) | Requirements and acceptance standards |
| `<project>-tracking.md` | Internal executors | Progress, observations, acceptance results |

Plus one private note, `MOC-<project>.md`: your own entry point with the doc index (including which doc depends on which), the date-change checklist and private notes. It is never shared and does not count toward the one to three files.

And it applies six rules:

1. **Single source of truth:** dates and owners live only in the plan; other docs say "see plan §X.X".
2. **Split by audience:** every doc starts with an "Audience:" line; docs for outsiders never mention internal arrangements.
3. **No to-dos in documents:** action items go to your task tracker; docs keep only observations and decisions.
4. **One line per revision:** the changelog records only which decision changed.
5. **Ask before creating a new file:** new content goes into the existing shared files first.
6. **No empty sections:** no placeholder headings.

When a date, owner or requirement changes, it follows four steps:

1. **List the impact:** which files and sections are affected, from the MOC dependency column. You confirm first.
2. **Update the source of truth first:** the plan for dates and owners, the spec for requirements.
3. **Update related docs in one pass:** in the same conversation, reading only the related files.
4. **Cross-check:** dates, versions, field names, feature names and references agree.

Task status stays in your task tracker (spreadsheet, issue tracker), not in the documents. Claude asks before it edits files, exports a PDF or syncs to a shared drive.

### How it differs from the product-management plugin

Claude's product-management plugin writes the content of one document at a time: a spec, a roadmap, a stakeholder update. lean-project-docs manages how your documents relate to each other. Use them together: the plugin writes the content, lean-project-docs keeps the documents from contradicting each other.

| | product-management plugin | lean-project-docs |
| --- | --- | --- |
| Focus | Content of one doc (spec, roadmap, status update) | How your docs relate to each other |
| Dates and owners | Each doc writes its own | Written once, in the plan only |
| When a date moves | Update each doc yourself | Checklist of every place to change |
| Different readers | One version per message | Separate files; outsiders never see internal notes |
| Number of docs | Grows with each request | One to three shared files, plus your private MOC |

### Install

#### Claude Code: macOS / Linux

For all your projects:

```bash
git clone https://github.com/rachelprtsai/lean-project-docs.git
mkdir -p ~/.claude/skills
cp -r lean-project-docs/lean-project-docs ~/.claude/skills/
```

For one project only (run inside that project's folder):

```bash
git clone https://github.com/rachelprtsai/lean-project-docs.git /tmp/lean-project-docs
mkdir -p .claude/skills
cp -r /tmp/lean-project-docs/lean-project-docs .claude/skills/
```

#### Claude Code: Windows (PowerShell)

For all your projects:

```powershell
git clone https://github.com/rachelprtsai/lean-project-docs.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force lean-project-docs\lean-project-docs "$HOME\.claude\skills\"
```

For one project only (run inside that project's folder):

```powershell
git clone https://github.com/rachelprtsai/lean-project-docs.git "$env:TEMP\lean-project-docs"
New-Item -ItemType Directory -Force ".claude\skills" | Out-Null
Copy-Item -Recurse -Force "$env:TEMP\lean-project-docs\lean-project-docs" ".claude\skills\"
```

After copying, you should have `~/.claude/skills/lean-project-docs/SKILL.md` (or `.claude/skills/lean-project-docs/SKILL.md` in your project). Start a new Claude Code session to pick it up.

#### Claude app (claude.ai)

1. Download `lean-project-docs.zip` from the [latest release](https://github.com/rachelprtsai/lean-project-docs/releases/latest).
2. In Claude, open **Settings > Capabilities > Skills** and upload the zip as a custom skill.

### Usage

Claude uses the skill when you start a new project or clean up project docs. You can also ask for it by name:

```text
Use lean-project-docs to set up the docs for our website redesign project.
```

```text
Our launch date moved from 3/15 to 3/29. Use lean-project-docs to update every doc that mentions it.
```

**Which model?** The difficulty comes from how the docs depend on each other, not from how many there are. Sonnet is a good default for about 10 related Markdown files. For restructuring, conflicting requirements or a major design change, let Opus analyze and Sonnet carry out the edits.

### Example

A small example project with three shared files and a MOC, written the way the skill lays it out, is in [`examples/website-redesign/`](examples/website-redesign/):

```text
website-redesign/
├── MOC-website-redesign.md        # private, not shared or counted: doc index, date-change checklist
├── website-redesign-plan.md       # the only place dates and owners are written
├── website-redesign-spec.md       # for developers and vendors
└── website-redesign-tracking.md   # progress, observations, acceptance records
```

### License

MIT, see [LICENSE](LICENSE).
