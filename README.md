# ibaraki-haichi-dashboard

配置ダッシュボード（HFO1）。GitHub Pages（main ブランチ）でそのまま公開している。

公開URL: https://takahirohayashi358244.github.io/ibaraki-haichi-dashboard/

## 本番とテスト版

本番とテスト版は同じ `index.html`。**開いた場所で自動的に切り替わる**（`window.HAICHI_TEST`。着車プランの `plan.html` と同じ決め方）。

| 開いた場所 | 動き |
|---|---|
| テスト用のアドレス（`raw.githack.com`・`localhost`） | テスト版：本番のデータを表示するだけ。Firebase への書き込みはすべて送らない、接続中の画面に名乗らない、Pick・Pack の自動修正の担当にならない。左下に紫の「テスト版」 |
| それ以外（GitHub Pages など） | 本番 |

1. `claude/haichi-v2` ブランチで直す（ファイルのコピーは作らない）。
2. テスト用URL（`https://raw.githack.com/TakahiroHayashi358244/ibaraki-haichi-dashboard/<コミット>/index.html`）で確認する。
3. 本番に出すときは、テスト用ブランチを main に取り込むだけ。

`index_v2.html` は前のテスト版のURLのために残しているだけで、`index.html` へ移る。

関係するページ・Firebase のデータの一覧は、ドックダッシュボードのリポジトリ（`ibaraki-dockdashboad`）の README を参照。
