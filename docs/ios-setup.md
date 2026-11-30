# iOSアプリ(TestFlight)のセットアップ

GitHubのMacサーバーでビルドし、TestFlightに自動でアップロードする構成です。手元のMacは要りません。
以下は**最初に一度だけ**行う作業です。ほとんどはiPhoneのSafariからできます。

## 1. App IDを登録する
[developer.apple.com](https://developer.apple.com/account/resources/identifiers/list) → Identifiers → **＋**
- App IDs → App → Continue
- Description: `BUTSUYOKU`
- Bundle ID: **Explicit** `com.shoshominn.butsuyoku`
- Capabilities は何も選ばずに Continue → Register

## 2. App Store Connectでアプリを作る
[App Store Connect](https://appstoreconnect.apple.com/apps) → アプリ → **＋ → 新規App**
- プラットフォーム: iOS
- 名前: `BUTSUYOKU`(ストア上で他のアプリと重複不可です。使えない場合は「BUTSUYOKU - ほしいもの」など)
- プライマリ言語: 日本語
- バンドルID: 手順1で登録した `com.shoshominn.butsuyoku`
- SKU: `butsuyoku`
- ユーザアクセス: 完全アクセス

## 3. API キーを作る
App Store Connect → **ユーザとアクセス → 統合 → App Store Connect API → チームキー → ＋**
- 名前: `GitHub Actions`
- アクセス: **Admin**(クラウド署名に必要です)
- 生成したら、次の3つを控えます
  - **キーID**
  - **Issuer ID**(一覧の上に表示)
  - **APIキーをダウンロード**(`.p8` ファイル。**ダウンロードは一度しかできません**)

## 4. Team ID を確認する
[developer.apple.com/account](https://developer.apple.com/account) → メンバーシップの詳細 → **チームID**(英数字10文字)

## 5. GitHub に Secrets を登録する
リポジトリの **Settings → Secrets and variables → Actions → New repository secret** で4つ登録します。

| Name | 値 |
|---|---|
| `ASC_KEY_ID` | 手順3のキーID |
| `ASC_ISSUER_ID` | 手順3のIssuer ID |
| `ASC_PRIVATE_KEY` | `.p8` ファイルの中身すべて(`-----BEGIN PRIVATE KEY-----` から `-----END PRIVATE KEY-----` まで) |
| `APPLE_TEAM_ID` | 手順4のチームID |

> `.p8` の中身をiPhoneでコピーするのが難しい場合は、この手順だけMacで行うのが確実です。
> Secrets は暗号化して保存されるので、リポジトリが公開でも他人には見えません。

## 6. TestFlight に自分を追加する
App Store Connect → BUTSUYOKU → **TestFlight → 内部テスト → ＋** でグループを作り、自分(Apple ID)を追加します。
iPhoneには [TestFlight](https://apps.apple.com/jp/app/testflight/id899247664) アプリを入れておきます。

## 7. ビルドする
GitHub → **Actions → 「iOS → TestFlight」 → Run workflow**
- ビルドに10〜15分、そのあとAppleでの処理に5〜15分ほどかかります
- 処理が終わるとTestFlightアプリに届くので、「インストール」を押します

## その後の運用
- `main` にアプリの変更が入ると、自動でビルドしてTestFlightに配信します
- TestFlightのビルドは**90日で期限切れ**になります。期限が近づいたら「Run workflow」を押して作り直してください
- データは新しいビルドに更新しても残ります(アプリを削除すると消えます)
