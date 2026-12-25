# キャチロボ2027 共同開発ルール

WindowsのClaude Code(ハード担当)とLinuxのClaude Code(ソフト担当)が、このフォルダを共有して開発する。
会話の内容は相手のClaudeに伝わらない。必要なことは必ずファイルに書く。

## 担当

| 場所 | 内容 | 編集する側 |
|---|---|---|
| `hardware/` | STEP・STL・図面 | Windows |
| `software/` | ROS 2・マイコン・制御・試験 | Linux |
| `spec/robot.yaml` | 寸法・歯車比・IDなどの正式な値 | 両方(各項目の `owner` の側) |
| `handover/` | 相手への依頼・変更連絡 | 両方 |

自分のOSを確認し、相手の担当は編集しない。変更してほしいときは `handover/` で依頼する。

## 作業の始めと終わり

1. 始め: `spec/robot.yaml` と、`handover/` の「未対応」の連絡を読む。
2. 終わり: 値を変えたら `spec/robot.yaml` を更新し、理由を `handover/` に書く。

## 守ること

- 未確定の値は `null` のままにする。推測で埋めない。
- `status: confirmed` にするのは、人が確認した値だけ。
- `confirmed` でない値や `null` を使って実機を動かさない。
- 値が食い違うときは `spec/robot.yaml` を正とし、ユーザーに確認する。
- 単位は項目名に付ける(`_mm`, `_deg`, `_kg`, `_nm`, `_rpm`)。
- commit・pushは、ユーザーに指示されたときだけ行う。
- パスワードやトークンを書かない。
- ユーザーへの説明は日本語で、手順には番号と理由を付ける。
