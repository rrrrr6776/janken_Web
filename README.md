# 第8回個人課題：じゃんけんアプリ＆占いアプリ

## 1. 動作確認方法
1. プロジェクトディレクトリで以下を実行してサーバーを起動します。
   ```bash
   $ pyenv local 3.14.4
   $ python main.py
   ```
2. ブラウザで `http://localhost:8888/` にアクセスします。
   - じゃんけんアプリ: `http://localhost:8888/janken`
   - 占いアプリ: `http://localhost:8888/uranai`

## 2. 占いアプリのメッセージ一覧（5段階）
| 占い結果（段階） | 表示メッセージ |
| :---: | :--- |
| 5 | 最高の一日になります！何事もうまくいくでしょう。 |
| 4 | 良いことがありそうです。積極的に行動しましょう。 |
| 3 | 平穏な一日です。いつも通りのペースを大切に。 |
| 2 | 少し注意が必要な日です。忘れ物に気をつけましょう。 |
| 1 | 今日は無理をせず、ゆっくり休むのが吉です。 |
| 入力不備時 (1) | 入力不備で占えませんでした |

## 3. デザイン・実装で工夫したポイント
<img width="1410" height="830" alt="スクリーンショット 2026-12-03 9 49 04" src="https://github.com/user-attachments/assets/c01b1de8-4934-4b30-9676-6702e1c3b56c" />
- 占いの不思議さを表現するために、紫と黄色を主体とした。
<img width="566" height="536" alt="スクリーンショット 2026-12-03 10 01 15" src="https://github.com/user-attachments/assets/d6ccaf9b-26fd-42a5-ad3b-e2f5daa39eea" />
<img width="579" height="515" alt="スクリーンショット 2026-12-03 10 00 00" src="https://github.com/user-attachments/assets/33622bb4-6a9c-4cf4-a620-79f3f1f6642c" />
<img width="586" height="547" alt="スクリーンショット 2026-12-03 9 59 34" src="https://github.com/user-attachments/assets/8544598d-a9f0-4d98-b4c0-9d28ab1a6171" />
<img width="563" height="504" alt="スクリーンショット 2026-12-03 10 03 02" src="https://github.com/user-attachments/assets/b5b6d961-449b-465b-921b-be3fb0247ec5" />
<img width="547" height="534" alt="スクリーンショット 2026-12-03 10 02 24" src="https://github.com/user-attachments/assets/0677b8ef-036f-416b-96fe-80496858f18c" />
<br>
- 結果画面は各ランクごとに違うカラー( 5の場合はイエロー、4の場合はオレンジ、3の場合はグリーン、2の場合はブルー、1の場合はグレー )の枠線が表示されるようにした。
