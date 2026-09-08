# Cursor → ChatGPT Codex 全リポジトリ引き継ぎ

**作成日:** 2026-09-08  
**元データ:** 手元 `C:\Users\mitsu\src` のフォルダ一覧（写真共有）  
**目的:** Cursor契約終了後、ChatGPT Codex で全案件を継続できるようにする

---

## 0. 写真で確認したリポジトリ一覧（全6件）

| # | フォルダ名 | フルパス |
|---|---|---|
| 1 | creating-visual-explainers | `C:\Users\mitsu\src\creating-visual-explainers` |
| 2 | kpi-automation | `C:\Users\mitsu\src\kpi-automation` |
| 3 | personal-visual-explainers | `C:\Users\mitsu\src\personal-visual-explainers` |
| 4 | question-design-coach | `C:\Users\mitsu\src\question-design-coach` |
| 5 | sns-automation | `C:\Users\mitsu\src\sns-automation` |
| 6 | workspace-ui-kit | `C:\Users\mitsu\src\workspace-ui-kit` |

**補足（GitHub）**

- 公開GitHubで確認できたもの: `https://github.com/mitsukunitsujimoto/JudgementOS`
- 上記6フォルダは GitHub 公開リポジトリ名としては見つからず、**手元ローカル（＋社内Git等）管理の可能性が高い**
- `JudgementOS` は `creating-visual-explainers` 系のクラウド作業先として使われてきた経緯あり

---

## 1. この文書の確度

| リポジトリ | Cursorエージェントが詳しい度 | 備考 |
|---|---|---|
| personal-visual-explainers | **高** | アルプス向け研修プレイヤーの本丸。本チャットで深く作業 |
| creating-visual-explainers / JudgementOS | **中〜高** | 図解ツール・JudgmentOS・納品物置き場。SSOTサインあり |
| kpi-automation | **低** | 本チャット未詳。README要確認 |
| question-design-coach | **低** | 本チャット未詳。README要確認 |
| sns-automation | **低** | 本チャット未詳。README要確認 |
| workspace-ui-kit | **低** | 本チャット未詳。README要確認 |

→ Codex には「低」の4つは、各フォルダの `README.md` / `package.json` / 直近コミットを読んで役割を補完するよう指示すること。

---

## 2. リポジトリ別サマリー

### 2-1. personal-visual-explainers（最重要・顧客納品）

- **役割:** 問題解決研修「決定分析・リスク分析」学習プレイヤー
- **クライアント:** アルプス／ABC研修カウンセリング課
- **本番URL:** https://diagram-kan-master-audio.surge.sh
- **納品:** `output\delivery\problem-solving-player_v1.2.zip`（外側1本をBox提出）
- **正本SSOT:** `SSOT-kenshu-video.md`
- **主要スクリプト:**
  - `scripts\build-kan-master-player.mjs`
  - `scripts\deploy-kan-master-surge.mjs`
  - `scripts\generate-delivery-docs.mjs`
  - `scripts\package-kan-master-delivery.mjs`
- **詳細引き継ぎ:** 同梱の `CURSOR_TO_CODEX_HANDOFF.md`（案件特化版）も参照

### 2-2. creating-visual-explainers

- **役割:** 図解自動生成スキル／図解HTML制作リポジトリ
- **関係:** `SSOT-kensyu-video.md` があり、研修動画の正本は personal-visual-explainers と明記
- **GitHub対応:** 作業の一部は `JudgementOS` に載っている
- **典型成果:** `output\` 配下の図解HTML、スキル `.claude/skills/creating-visual-explainers\`

### 2-3. JudgementOS（GitHub）

- **URL:** https://github.com/mitsukunitsujimoto/JudgementOS
- **役割:** JudgmentOS関連＋今回の納品ZIP／Codex引き継ぎ文書の置き場
- **ブランチ例:** `cursor/delivery-v12-20260825-821c`
- **PR:** https://github.com/mitsukunitsujimoto/JudgementOS/pull/2
- **含むもの:** `output/delivery/problem-solving-player_v1.2.zip`、`docs/CURSOR_TO_CODEX_HANDOFF.md` 等

### 2-4. kpi-automation

- **手元パス:** `C:\Users\mitsu\src\kpi-automation`
- **推定:** KPI収集・集計・レポート自動化（名称より）
- **Codexへの依頼:** README・package.json・主要スクリプトを読んで「目的／起動方法／依存」を3行で要約し、この文書に追記

### 2-5. question-design-coach

- **手元パス:** `C:\Users\mitsu\src\question-design-coach`
- **推定:** 問い設計・コーチング支援ツール（名称より）
- **Codexへの依頼:** 同上で要約追記

### 2-6. sns-automation

- **手元パス:** `C:\Users\mitsu\src\sns-automation`
- **推定:** SNS投稿・運用自動化（名称より）
- **Codexへの依頼:** 同上で要約追記

### 2-7. workspace-ui-kit

- **手元パス:** `C:\Users\mitsu\src\workspace-ui-kit`
- **推定:** UIコンポーネント／デザインキット（名称より）
- **Codexへの依頼:** 同上で要約追記

---

## 3. 契約終了前バックアップ（全リポジトリ）

PowerShell:

```powershell
$src = "C:\Users\mitsu\src"
$dest = "D:\backup\src-20260908"   # 保存先は適宜変更（外付け等）
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item "$src\*" $dest -Recurse -Force
Write-Host "Backup done -> $dest"
```

最低限必ず残すもの:

- [ ] `personal-visual-explainers` 全体（特に `output\delivery\` と `output\audio*`）
- [ ] `creating-visual-explainers` 全体
- [ ] 本ファイル
- [ ] Surge ログイン情報
- [ ] 顧客提出済みZIPのコピー

---

## 4. Codex への最初の指示文（全リポジトリ版・コピペ用）

```
あなたは株式会社インサイトパワーズの制作・開発支援AIです。
Cursorから全リポジトリを引き継ぎます。

手元のリポジトリ（すべて C:\Users\mitsu\src 配下）:
1. creating-visual-explainers
2. kpi-automation
3. personal-visual-explainers  … 最重要（アルプス向け研修プレイヤー）
4. question-design-coach
5. sns-automation
6. workspace-ui-kit

追加で GitHub: https://github.com/mitsukunitsujimoto/JudgementOS

まずやること:
A. この引き継ぎファイルを読む
B. personal-visual-explainers の SSOT-kenshu-video.md と output/delivery を確認
C. 残り4リポジトリ（kpi / question-design-coach / sns / workspace-ui-kit）は
   各 README.md と package.json を読み、目的・起動方法・注意点を要約する

本番視聴URL: https://diagram-kan-master-audio.surge.sh
顧客提出ZIP: problem-solving-player_v1.2.zip（外側1本）

以後、質問がどのリポジトリか不明なときは必ず確認してから作業すること。
```

---

## 5. アルプス案件だけ深掘りしたいとき

案件特化版（決定・リスク分析）:

- `docs/CURSOR_TO_CODEX_HANDOFF.md`
- https://github.com/mitsukunitsujimoto/JudgementOS/blob/cursor/delivery-v12-20260825-821c/docs/CURSOR_TO_CODEX_HANDOFF.md

---

## 6. 直近の顧客対応メモ（アルプス）

- Web学習プレイヤーの一時タイムアウトクレームあり
- 原因判断: Surge側の一時的不通が本命
- 恒久策: 納品ZIPの社内Web展開

---

**最終更新:** 2026-09-08  
写真共有により `C:\Users\mitsu\src` 配下6リポジトリを全件リスト化。
