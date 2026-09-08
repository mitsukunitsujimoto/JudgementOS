# Cursor → ChatGPT Codex 引き継ぎパッケージ

**作成日:** 2026-09-08  
**作成者:** Cursor Cloud Agent（決定分析とリスク分析の動画）  
**目的:** Cursor契約終了後も、ChatGPT Codex で同一案件を継続できるよう、成果物・経緯・運用情報を一括で渡す。

---

## 0. まず知っておくこと（引き継ぎの限界）

| 項目 | CursorからCodexへ |
|---|---|
| **チャット履歴そのもの** | **自動移行不可**（本ファイルがその代替） |
| **コード／成果物ファイル** | GitHub・手元フォルダから引き継ぎ可 |
| **公開URL（Surge）** | そのまま利用可（アカウントは既存） |
| **納品ZIP** | GitHub／手元に保存済みなら利用可 |

→ Codex には **本ファイルを最初に読ませる**こと。必要なら関連パスも添付する。

---

## 1. 案件の正体

- **案件名:** 問題解決研修「決定分析・リスク分析」学習プレイヤー
- **クライアント:** アルプスアルパイン／アルプス ビジネス クリエーション（ABC研修カウンセリング課）
- **制作:** 株式会社インサイトパワーズ（辻本 光邦）
- **納品形態:** MP4ではなく、ブラウザ型対話プレイヤー（①会話・②分析プロセス・③気づきメモ）
- **正式版:** v1.2（納品日表記は改訂版で 2026-08-25）

---

## 2. 重要URL

| 用途 | URL |
|---|---|
| **受講者向け視聴（本番）** | https://diagram-kan-master-audio.surge.sh |
| 決定分析HTML単体 | https://diagram-decision-analysis-demo.surge.sh |
| リスク分析HTML単体 | https://diagram-risk-analysis-demo.surge.sh |
| 納品物GitHub PR | https://github.com/mitsukunitsujimoto/JudgementOS/pull/2 |
| 納品ZIP（GitHub） | https://github.com/mitsukunitsujimoto/JudgementOS/blob/cursor/delivery-v12-20260825-821c/output/delivery/problem-solving-player_v1.2.zip |
| Cursorエージェント | https://cursor.com/agents/bc-8323c8ca-18b2-4ef1-af4a-be94c59b821c |

---

## 3. 手元フォルダ（Windows）

### 本体（プレイヤー開発の正本）

```
C:\Users\mitsu\src\personal-visual-explainers\
```

特に重要:

```
SSOT-kenshu-video.md
output\kan-master-audio-player.html
output\audio\                  … 決定分析WAV
output\audio-risk\             … リスク分析WAV
output\delivery\problem-solving-player_v1.2.zip
output\delivery\20260825_提出一式_v1.2\
scripts\build-kan-master-player.mjs
scripts\deploy-kan-master-surge.mjs
scripts\generate-delivery-docs.mjs
scripts\package-kan-master-delivery.mjs
```

### 図解／別リポジトリ（Cursorでよく開いていた側）

```
C:\Users\mitsu\src\creating-visual-explainers\
```

および GitHub:

```
https://github.com/mitsukunitsujimoto/JudgementOS
```

※ `SSOT-kensyu-video.md`（JudgementOS側）は「正本は personal-visual-explainers にある」というサインのみ。

---

## 4. 納品ZIPの構造（必ず理解すること）

**同名ZIPが2段ある。**

```
【外側】problem-solving-player_v1.2.zip  ← Box提出用（約91〜154MB）
  └ 解凍 → 20260825_問題解決研修_決定分析・リスク分析_v1.2/
       ├ problem-solving-player_v1.2.zip  ← 内側＝社内Web展開用プレイヤー本体
       ├ 受講者向け_視聴手順.pdf
       ├ IT向け_社内Web展開手順.pdf（改訂版）
       └ 納品メモ.txt
```

- **顧客に渡す:** 外側ZIP 1本
- **ITが社内Webに載せる:** 内側ZIPを展開して HTTPS 公開
- **受講は当面:** Surge URL で可（社内展開完了を待たなくてよい）

---

## 5. 「当面」の意味（顧客質問の回答）

旧IT手順文:

> 社内Webへ展開する場合も、当面は下記URLでの視聴案内が可能です。

意味:

- **正しい:** 社内Web展開が終わるまで待たず、本番URLで受講案内してよい
- **誤り:** 試用・仮URLという意味ではない

改訂版PDFでは「当面」をやめ、「社内Web展開との関係」表に書き換え済み。

---

## 6. 直近の顧客クレーム（2026-09頃）

### 内容

- 差出: ABC研修カウンセリング課 高橋 志乃 様
- Web学習プレイヤーで一時的アクセスエラー
- AM複数名・PM受講生1名
- 症状: 応答遅延 → 「ページに到達できません」（タイムアウト）
- 社内NW障害通達なし／翌朝は復旧

### 原因判断

- **本命:** 視聴URL公開基盤（Surge）側の一時的な応答遅延／不通
- プレイヤー本体バグや社内LAN単独障害の可能性は低い
- こちらでもその後 HTTP 200 を確認

### 返信件名例

`【ご回答】Web学習プレイヤーの一時的なアクセスエラーについて`

恒久策の提案: 納品ZIPの社内Web展開で Surge 依存を下げる。

---

## 7. 技術スタック（要約）

- 静的Web（HTML + WAV多数 + 教材HTML + xlsシート）
- 3ペインUI（会話／分析プロセス／気づき・学び）
- セリフ数（v1.2時点）: 決定 **118**／リスク **90**
- 音声: VOICEVOX 生成WAV
- 公開: Surge（`diagram-kan-master-audio.surge.sh`）
- 再生ジャンプにキーワード表示あり（`マスター 01｜動画の目的の説明` 形式）
- 再生速度: 0.93× / 1.0× / 1.15× / 1.25×
- 「分析と同期」: 手動スクロールでOFF、再ONで再同期

### よく使うコマンド（personal-visual-explainers）

```powershell
cd C:\Users\mitsu\src\personal-visual-explainers
node scripts/build-kan-master-player.mjs
node scripts/deploy-kan-master-surge.mjs
# 納品再生成
$env:DELIVERY_VERSION="1.2"
$env:DELIVERY_DATE="20260825"
node scripts/package-kan-master-delivery.mjs
```

---

## 8. スコープ／未完・注意

| 項目 | 状態 |
|---|---|
| 決定・リスク学習プレイヤー | 正式納品済み（v1.2） |
| 分析シート | 同梱済み（xls） |
| フォロー研修指示書 | **本納品必須だったが、打合せ時点では「現時点不要」の整理あり** |
| ダブルクリックジャンプ等 | 要望対応で見送りあり（客先要望対応一覧参照） |
| 音声断続停止 | こちら再現不可、情報提供があれば検討、と回答方針 |
| Surge可用性 | 一時不通リスクあり → 社内展開推奨 |

---

## 9. Codex への最初の指示文（コピペ用）

```
あなたは株式会社インサイトパワーズの制作支援AIです。
アルプス向け「問題解決研修（決定分析・リスク分析）」学習プレイヤー案件を引き継ぎます。

まず次を読んでください:
1) この引き継ぎファイル全文
2) C:\Users\mitsu\src\personal-visual-explainers\SSOT-kenshu-video.md（あれば）
3) output/delivery/ 配下の納品物

本番視聴URL: https://diagram-kan-master-audio.surge.sh
納品ZIP: problem-solving-player_v1.2.zip（外側1本を顧客提出）

以後、納品物・顧客返信・不具合調査はこの前提で進めてください。
```

---

## 10. チャット履歴の扱い（現実的な方法）

Cursorの全チャットをChatGPTへ機械転送する公式手段はない。代わりに:

1. **本ファイルを正本にする**（推奨）
2. 重要なスレッドは Cursor から必要な箇所をコピーして `handoff-chat-excerpts.md` に追記
3. Cloud Agent の画面（上記URL）が残っている間に、重要回答をメモする
4. GitHub PR #2 と `personal-visual-explainers` のファイルを正とする

---

## 11. 契約終了前に手元で必ずやること（チェックリスト）

- [ ] `problem-solving-player_v1.2.zip` を手元 `personal-visual-explainers\output\delivery\` に保存
- [ ] 改訂版 `IT向け_社内Web展開手順.pdf` を保存
- [ ] 本ファイル（引き継ぎパッケージ）を保存
- [ ] Surge ログイン情報を控える（再デプロイ用）
- [ ] `personal-visual-explainers` を Git／外付け／Box 等でバックアップ
- [ ] 顧客提出メール／要望対応一覧の最新版をバックアップ
- [ ] Codex 用プロジェクトに本ファイルをアップロード

---

## 12. このファイルの場所

- JudgementOS ブランチ: `cursor/delivery-v12-20260825-821c`
- パス: `docs/CURSOR_TO_CODEX_HANDOFF.md`（本コミットで追加）
- あわせて: `output/delivery/` に納品物あり

---

**最終更新:** 2026-09-08  
Copyright © 2026 Insight Powers, Inc.
