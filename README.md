# 英独ニュース朝刊

毎朝、BBC と tagesschau の RSS から国際ニュースを集め、AI でテーマごとに整理して、自分だけが読めるページにします。

## 設定（Settings > Secrets and variables > Actions > New repository secret）

| 名前 | 中身 |
|---|---|
| `APP_PASSPHRASE` | 自分で決めた合言葉（16文字以上。ほかで使っていないもの） |
| `NTFY_TOPIC` | 通知の宛先名（推測されにくい文字列。ntfy アプリで同じ名前を購読） |
| `GEMINI_API_KEY` | Google AI Studio で作ったキー |
| `ANTHROPIC_API_KEY` | Claude を使う場合だけ |

Settings > Pages > Source を「GitHub Actions」にします。

## 動かす

Actions > 朝刊をつくる > Run workflow。以後は毎朝 6:17（予備 7:11）に自動で動き、8:00 に通知が届きます。

## AI の切り替え

Settings > Secrets and variables > Actions > Variables に `AI_PROVIDER` を作り、`gemini` か `claude` と入れます。両方のキーがあれば、片方が失敗したときにもう片方を使います。

## 公開範囲

リポジトリとページの URL は公開ですが、記事データは合言葉で暗号化されています。プログラム、更新日、通知の見出し（宛先名を知っている人のみ）は暗号化されません。
