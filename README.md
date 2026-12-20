# AI Factory Series 00｜Multi-Lens Brainstorm（多鏡頭隔離盲測工作流）

> **📚 AI Factory 開源系列導覽**  
> **📍 本篇：Series 00｜多鏡頭腦力激盪** → [Series 01｜5 分鐘雙 Agent 起手式](https://github.com/TaylorShiehUSI/orca-dual-agent-quickstart) → [Series 02｜軟體開發閉環手冊](https://github.com/TaylorShiehUSI/dual-ai-worktree-loop-playbook) → [Series 03｜LINE + GAS + Muse 生活實戰](https://github.com/TaylorShiehUSI/ai-factory-line-orca-thsr) → [Series 04｜本機唯讀複核工具](https://github.com/TaylorShiehUSI/ai-factory-local-reviewer) → [Core｜總架構與治理藍圖](https://github.com/TaylorShiehUSI/local-ai-factory)  
> **目前位置**：`Series 00`（零程式碼入門：3 個隔離 Worktree 反從眾決策）｜**建議下一步**：[Series 01｜5 分鐘雙 Agent 起手式](https://github.com/TaylorShiehUSI/orca-dual-agent-quickstart)

> **別再把單一 AI 對話框當成神諭。**  
> 零程式碼、純 Markdown、15 分鐘：用 3 個互相看不見的 Git Worktree，逼出單一視窗永遠聊不出來的盲點與視角衝突。

---

## 60 秒體驗：叫你現在開著的 AI 來面試這個 Repo

懶得讀長文件？直接把下面這段貼給你正在用的 **Claude / Cursor / Antigravity / Codex**：

```text
請讀取這個 Repo 的 AGENTS.md 與 examples/01-promote-ai-factory/DECISION.md，
用 60 秒問我 3 個問題，幫我診斷我現在用 AI 思考或做決策時最容易踩的盲點，
並幫我判斷「值不值得花 15 分鐘用這套多鏡頭隔離盲測跑一次我手邊的題目」。
```

---

## 為什麼單一對話框不夠用？

在同一個視窗裡叫 AI「先發散、再批評、再收斂」，後面的回答會被前面默默帶偏——這叫**對話框從眾效應（Sycophancy）**。

本工作流借用攝影與決策哲學的「**三顆鏡頭**」概念，在 **3 個完全隔離的 Git Worktree** 裡同時對同一份 `BRIEF.md` 盲測，彼此完全看不到對方答案，最後由人類並排檢視 Diff 並拍板 `DECISION.md`：

| 隔離鏡頭（Worktree） | 角色立場 | 建議執行引擎 | 核心任務 |
| :--- | :--- | :--- | :--- |
| `wt-diverge` | 瘋狂發散者 | 主力 AI Agent | 禁止自我審查，提出 5 條截然不同的破題切角 |
| `wt-critic` | 毒舌投資人／魔鬼代言人 | **不同模型／唯讀 CLI**（如 `codex`） | 事前驗屍（Pre-mortem），狠批偽需求與自嗨假設 |
| `wt-builder` | 兩週內落地工程師 | 主力 AI Agent | 死守 14 天、單人 ≤ 12 小時工時的 MVP 與驗收紅線 |

> **為什麼比 Code Review 還有趣？**  
> Code Review 抓的是「程式哪裡寫錯」；三線隔離盲測做的是 **「認知 Review」**——把你自己沒意識到的盲點並排攤在陽光下。

---

## 3 分鐘直接看真實實例（免 Clone、網頁直接點）

本 Repo 附上一場真實跑完的 15 分鐘完整演練紀錄——題目正是「**如何推廣 AI Factory 開源專案，讓一般人 3 分鐘看懂並真的想動手用？**」：

1. **同一份起點**：[BRIEF.md](examples/01-promote-ai-factory/BRIEF.md)
2. **三線隔離盲測原始產出**（互相完全看不到對方）：
   - 瘋狂發散者：[proposals/diverge.md](examples/01-promote-ai-factory/proposals/diverge.md)（提出「別叫人類讀 README，叫訪客的 AI 來面試 Repo」）
   - 唯讀 Codex 毒舌投資人：[proposals/critic.md](examples/01-promote-ai-factory/proposals/critic.md)（直接打臉「別把裝修 README 當需求驗證」，立下 5 人盲測硬紅線）
   - 兩週落地工程師：[proposals/builder.md](examples/01-promote-ai-factory/proposals/builder.md)（死守 11.5 小時工時，砍光官網與影片）
3. **人類並排對照後的最終拍板**：[DECISION.md](examples/01-promote-ai-factory/DECISION.md)（含共識點 / 核心衝突 / 勝出方案 / 淘汰點子與原因）
4. **方法論反思隨筆**：[三顆鏡頭看同一座山](examples/01-promote-ai-factory/reflection-three-lenses.md)

---

## 15 分鐘自己跑一次（Quickstart）

> 建議在**非雲端同步目錄**（例如 `C:\dev\` 或 `~/dev/`）建立實驗 Repo，避免 OneDrive / Dropbox 與 Git Worktree 搶檔；最後只將乾淨的 `DECISION.md` 單向存進你的 Obsidian 或個人筆記庫。

### 1. 複製骨架並填寫 `BRIEF.md`（3 分鐘）
複製 `templates/` 內的 `BRIEF.template.md`（改名為 `BRIEF.md`）與 `roles/` 到你的實驗 Repo 並 commit 到 `main`。

### 2. 從 `main` 開出 3 個隔離 Worktree（1 分鐘）
```bash
git worktree add -b wt-diverge ../brainstorm-wt-diverge main
git worktree add -b wt-critic  ../brainstorm-wt-critic  main
git worktree add -b wt-builder ../brainstorm-wt-builder main
```

### 3. 三線盲測各自產出 `proposals/*.md`（6 分鐘）
- `wt-diverge`：只讀 `BRIEF.md` + `roles/01-diverge.md` → 寫入 `proposals/diverge.md`
- `wt-critic`：只讀 `BRIEF.md` + `roles/02-critic.md` → 寫入 `proposals/critic.md`（建議用**不同模型或唯讀 CLI**，例如 Windows PowerShell 透過 stdin pipe 執行唯讀 `codex -c 'mcp_servers={}' -c 'notify=[]' exec -s read-only --ephemeral`）
- `wt-builder`：只讀 `BRIEF.md` + `roles/03-builder.md` → 寫入 `proposals/builder.md`

### 4. 並排檢視 Diff 並收斂成 `DECISION.md`（5 分鐘）
在 **Orca**（或任何支援 Git Worktree 的工具）並排比較三個分支的衝突，最後由你拍板收斂成一份 `DECISION.md`（必含：**共識點 / 核心衝突 / 勝出方案 / 淘汰點子與淘汰原因**）。

---

## 誠實揭露：成本護欄與已知限制（Limitations）

- **什麼時候不該用這套流程？**  
  如果你只是要查一個語法、潤飾一封 Email、或做一個可逆的低風險小決定，**直接問 ChatGPT / Claude 更快**，千萬不要殺雞用牛刀。
- **預估 Token 成本**  
  本工作流為純 Markdown 單輪生成，沒有無限迴圈風險。以單次三線盲測實測為例，單線約消耗 5,000–10,000 tokens，三線合計約 **\$0.03 – \$0.15 USD**（視所選模型而定）。
- **核心限制**  
  三顆鏡頭只能幫你把盲點攤在陽光下，**不能替你承擔後果**。最後的取捨與驗證（例如拿去給真實受眾盲測），仍必須由人類自己執行。

---

## AI Factory 系列定位

本專案屬於 **AI Factory 開源系列・Series 00（零程式碼入門篇，對應六大場景 S2）**，用來在不寫一行程式碼的情況下，快速體驗「**角色隔離 × 跨模型制衡 × 人類拍板收斂**」的核心治理思維。

- **下一步動手寫程式（5 分鐘沙盒）**：[Series 01｜orca-dual-agent-quickstart](https://github.com/TaylorShiehUSI/orca-dual-agent-quickstart)
- **想看完整六層架構與威脅模型**：[Core｜local-ai-factory](https://github.com/TaylorShiehUSI/local-ai-factory)

License: [MIT](LICENSE)
