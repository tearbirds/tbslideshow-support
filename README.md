# TBスライドショー サポートサイト

App Store の「サポート URL」と「プライバシーポリシー URL」に登録する公開ページ。

| ファイル | 用途 | 公開後の URL |
| --- | --- | --- |
| `index.html` | サポート（使い方・FAQ・問い合わせ先） | `https://tearbirds.github.io/tbslideshow-support/` |
| `privacy.html` | プライバシーポリシー | `https://tearbirds.github.io/tbslideshow-support/privacy.html` |

アプリ本体のソースは別リポジトリ（非公開）にあり、ここには含まれない。

## 公開手順

1. GitHub で公開リポジトリ `tbslideshow-support` を作る（README は追加しない）
2. `git push -u origin main`
3. リポジトリの Settings → Pages → Source を `Deploy from a branch` / `main` / `/ (root)` に設定
