# 神々の島づくり

山の神・川の神・人類が未開の島を取り合う、3人用の陣取りボードゲーム。

- 1台の端末を回して遊ぶモード（CPU対戦あり）
- 部屋コードを使ったオンライン対戦（Firebase Realtime Database で同期、匿名ログイン）

## 構成

- `index.html` … ゲーム本体（1ファイル）
- `database.rules.json` … Realtime Database のセキュリティルール（Firebase コンソールのルールタブに貼り付け）

## 公開

GitHub Pages（Settings → Pages → Branch: main / root）で公開する。
