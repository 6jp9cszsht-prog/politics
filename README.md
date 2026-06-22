# ザル法 (Zaruho)

風刺系シビックス・カードゲーム。Web 本体（`www/index.html`）を **Capacitor** で iOS アプリ化し、
**Codemagic CI** を使って Mac なしでビルド → 署名 → TestFlight / App Store へ提出します。

- **App 名**: ザル法
- **Bundle ID / App ID**: `jp.zaruho.app`
- **Web 本体**: `www/index.html`（ゲームのすべて）

## リポジトリ構成

```
.
├── www/index.html        # ゲーム本体（Web）
├── capacitor.config.json # Capacitor 設定（appId / appName / プラグイン）
├── package.json          # Capacitor 依存
├── codemagic.yaml        # CI: iOS ビルド→署名→TestFlight 提出
└── .gitignore            # ios/, build/, node_modules/ は生成物なので除外
```

`ios/` ディレクトリは CI 上で `npx cap add ios` により生成されるため、リポジトリには含めません。

## App Store へ出すまでの手順

ビルドと提出は [Codemagic](https://codemagic.io) が行います。以下は **一度だけ** 必要な準備です。

### 1. Apple 側の準備
1. [Apple Developer Program](https://developer.apple.com/programs/)（年 $99）に登録。
2. [App Store Connect](https://appstoreconnect.apple.com) で Bundle ID `jp.zaruho.app` の App を新規作成。
3. App Store Connect → **Users and Access → Integrations → App Store Connect API** で
   API キー（`.p8`）を発行し、**Issuer ID / Key ID / .p8 ファイル** を控える。

### 2. Codemagic 側の準備
1. Codemagic に GitHub でログインし、この **`politics` リポジトリを接続**。
2. **Teams → Integrations → App Store Connect** に、手順 1-3 の API キーを登録し、名前を付ける。
3. `codemagic.yaml` の `<ASC_KEY>` を、その登録名に置き換える。
4. **Code signing**: `distribution_type: app_store` の managed signing を有効化
   （Codemagic が証明書・プロファイルを自動管理）。

### 3. ビルド実行
- Codemagic で `Zaruho iOS` ワークフローを起動（push で自動実行も可）。
- 成功すると IPA が生成され、`submit_to_testflight: true` により **TestFlight** へ自動アップロード。
- TestFlight で動作確認後、App Store Connect から審査提出 → リリース。

## ローカルで Mac を使う場合（任意）

Mac + Xcode があるなら CI を使わず手元でも可能です。

```bash
npm install
npx cap add ios
npx cap sync ios
npx cap open ios   # Xcode が開く → Signing 設定 → Archive → Distribute
```
