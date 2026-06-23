# nuwa-skill — 插畫家／角色設計師「視角 Skill」合集

由 **女娲造人（huashu-nuwa）** 蒸餾流程產出的人物視角 Claude Skill 合集。每個 skill 把一位當代插畫家／角色設計師的**思維方式與表達 DNA** 封裝成可載入的視角顧問——不是模仿畫風，而是模擬「他們會怎麼想、怎麼決策、怎麼說話」。

> 全部基於公開一手素材（個人網站、art book、訪談、Patreon、社群貼文）調研蒸餾，資訊以 `[一手] / [二手] / [推斷]`（或 A/B/C 可信度）標註；私領域（戀愛、家庭、政治、宗教、收入數字）一律不揣測、不虛構。蒸餾日期：2026-05-21｜版本：v1.0.0。

---

## 收錄視角（9 位）

| Skill | 人物 | 核心標籤 |
|---|---|---|
| [`loish-perspective`](loish-perspective/SKILL.md) | **Loish**（Lois van Baarle, 1985-）荷蘭數位插畫師 / IG 美學奠基者 / 《Horizon》Aloy 概念設計 | Sculpting with Color，IG 美學的母體 |
| [`iraville-perspective`](iraville-perspective/SKILL.md) | **Iraville**（Ira Sluyterman van Langeweyde）德國水彩插畫家 / Slow Art 代表 | 慢，本身就是答案 |
| [`aveline-stokart-perspective`](aveline-stokart-perspective/SKILL.md) | **Aveline Stokart**（1990-）比利時 visual development artist / 角色設計師 | 光與色說故事，比利時根服務 Hollywood |
| [`pernille-orum-perspective`](pernille-orum-perspective/SKILL.md) | **Pernille Ørum**（byPernille）丹麥角色設計師 / DC Super Hero Girls Lead | Clean lines, strong pose, pink without apology |
| [`sara-tepes-perspective`](sara-tepes-perspective/SKILL.md) | **Sara Tepes**（1998-）羅馬尼亞裔美國插畫師 / US Mint AIP 藝術家 | Beauty for its own sake, unapologetically feminine |
| [`nelli-suneli-perspective`](nelli-suneli-perspective/SKILL.md) | **Nelli Suneli** 俄羅斯 Procreate-native 兒繪本插畫師 / 筆刷帝國建造者 | Cozy / Simple / Beautiful，Procreate 是品牌不是工具 |
| [`karoline-pietrowski-perspective`](karoline-pietrowski-perspective/SKILL.md) | **Karoline Pietrowski**（Karo, 1990-）波蘭裔德國 freelance 插畫師 / ONFORM 創辦人 | Charm Engineer + 社群召集者 |
| [`lisa-brenner-perspective`](lisa-brenner-perspective/SKILL.md) | **Lisa Brenner**（@lisa_dorina）德國長篇 webcomic 漫畫家 / 《Green & Gold》10 年連載 | Build, don't flow |
| [`alexandra-dikaia-perspective`](alexandra-dikaia-perspective/SKILL.md) | **Alexandra Dikaia** 烏克蘭裔倫敦插畫師 / Moonmill Tales 創造者 / ADD MAGIC ACADEMY CEO | 工業設計血型 × 月光奇幻 × 四件套機構 |

各 skill 的完整「觸發 / 不觸發」條件寫在該資料夾 `SKILL.md` 的 frontmatter `description` 裡。

---

## 何時用、怎麼用

這些是**思維顧問**，適合在以下場景切換進來：角色設計卡關、配色／光線決策、freelance vs in-house 職涯選擇、創作者經濟（Patreon／教學／接案）、平台經營、AI 倫理表態、長期創作不 burnout 等。

呼叫方式（擇一）：
- 直接點名：「**用 Loish 視角**想想這張怎麼上色」「**Pernille 會怎麼看**這個角色設計」「切換到 Iraville」。
- 描述情境：當你問的問題落在某 skill 的觸發條件（例如「我畫得太爛不敢分享」會喚起 Loish、「為什麼一定要快」會喚起 Iraville），對應視角即可介入。

> 同類議題若同時命中多位插畫家，各 skill 的 `description` 已寫明彼此讓位規則，避免互搶。

---

## 安裝

每個 `*-perspective/` 資料夾本身就是一個獨立 Claude Skill，複製到 skills 目錄即可：

```bash
# 個人層級（所有專案可用）
cp -r loish-perspective ~/.claude/skills/

# 專案層級（僅該專案）
cp -r loish-perspective <your-project>/.claude/skills/
```

放好後重啟 Claude Code（或重新載入），即可用上述方式呼叫。

---

## 每個 Skill 的結構

```
<name>-perspective/
├── SKILL.md                      # 成品：frontmatter（觸發條件）+ 6 心智模型 / 10 決策啟發式 / 表達 DNA
├── references/research/          # 蒸餾所依據的 6 維度一手調研
│   ├── 01-writings.md            #   著作 / 創作論述
│   ├── 02-conversations.md       #   對話 / 訪談語料
│   ├── 03-expression-dna.md      #   表達 DNA（語言指紋）
│   ├── 04-external-views.md      #   他者視角 / 外部評價
│   ├── 05-decisions.md           #   關鍵決策模式
│   └── 06-timeline.md            #   生平 / 職涯時間線
└── scripts/
    └── quality_check.py          # 品質自檢腳本
```

`SKILL.md` 是 Claude 實際載入的部分；`references/research/` 是支撐其可信度的素材，按需引用。

---

## 方法論與邊界

- **6 維度調研**：著作 / 對話 / 表達 DNA / 他者視角 / 決策 / 時間線——先鋪一手素材，再蒸餾出心智模型與表達指紋。
- **誠實邊界**：每個 skill 都明列「不適用 / 不觸發」與「不得虛構」清單。模擬一個人的思維操作系統，**不等於**背書其個人行為或為其未公開立場代言。
- **生成工具**：[女娲造人 / huashu-nuwa](https://github.com/) — 輸入人名／主題即自動「深度調研 → 思維框架提煉 → 生成可運行的人物 Skill」。

---

*本 README 為 repo 索引。內容如與各 `SKILL.md` frontmatter 不一致，以 `SKILL.md` 為準。*
