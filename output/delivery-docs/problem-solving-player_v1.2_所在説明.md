# problem-solving-player_v1.2.zip の所在

## 結論（クライアント向け）

**Box 等で受け取った正式納品ZIPの中に入っています。** 別URLや別フォルダから個別に取得する必要はありません。

---

## 具体的な場所

### 手順

1. 正式納品で受け取った **`problem-solving-player_v1.2.zip`**（約154MB）を解凍する  
2. 次のフォルダが現れる  
   ```
   20260731_問題解決研修_決定分析・リスク分析_v1.2/
   ```  
3. その中にある **`problem-solving-player_v1.2.zip`** が、IT手順で言及しているプレイヤー本体です  

### 2段構造の図

```
【外側】problem-solving-player_v1.2.zip  ← Boxに置かれた提出用ZIP（154MB）
    │
    └─ 解凍
         └─ 20260731_問題解決研修_決定分析・リスク分析_v1.2/
              ├─ problem-solving-player_v1.2.zip  ← ★ IT展開対象（内側・約190MB相当）
              ├─ 受講者向け_視聴手順.pdf
              ├─ IT向け_社内Web展開手順.pdf
              └─ 納品メモ.txt
```

| どちらのZIPか | 用途 |
|---|---|
| **外側** | 納品物一式（PDF・メモ・内側ZIPを同梱） |
| **内側** | 社内Webサーバへ展開する静的Web一式 |

---

## 制作側の保管場所（参考・社内用）

```
C:\Users\mitsu\src\personal-visual-explainers\output\delivery\problem-solving-player_v1.2.zip
C:\Users\mitsu\src\personal-visual-explainers\output\delivery\20260731_提出一式_v1.2\
```

---

## よくある質問

**Q. 外側ZIPを解いただけでは動きますか？**  
A. 受講視聴は **https://diagram-kan-master-audio.surge.sh** で可能です。社内Webに載せる場合は、**内側ZIPをさらに展開**してください。

**Q. ファイル名が同じで紛らわしい**  
A. 外側＝「納品パッケージ」、内側＝「プレイヤー本体」と覚えてください。IT手順が指すのは**内側**です。
