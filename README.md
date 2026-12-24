# masamasa1029

C# を中心に業務アプリ開発をしているエンジニアです。趣味では、小さくて目的のはっきりしたツールを作るのが好きです。

関心分野: C# / JavaScript / TypeScript / Android / カスタムROM / OpenWrt / ネットワーク / 自宅サーバー / セルフホスト

## 作っているもの

### Android アプリ

- [AnimScaleTuner](https://github.com/masamasa1029/AnimScaleTuner) — アニメーション倍率3種を0.00〜1.00倍まで0.01刻みで設定する小さなアプリ
- [AdbToggle](https://github.com/masamasa1029/AdbToggle) — USBデバッグの有効・無効を画面とクイック設定タイルから切り替えるアプリ（root必須）
- [QrTextGen](https://github.com/masamasa1029/QrTextGen) — テキストからQRコードを生成するだけの最小のアプリ（権限なし）
- [QrTextScan](https://github.com/masamasa1029/QrTextScan) — QRコードとバーコードを読み取るだけの最小のアプリ（権限はカメラだけ）
- [RefreshRateTuner](https://github.com/masamasa1029/RefreshRateTuner) — 画面リフレッシュレートの上限・下限をスライダーで設定するアプリ（rootまたはShizukuが必要）
- [ScreenOffAssist](https://github.com/masamasa1029/ScreenOffAssist) — ホームボタン長押し（アシスト）で画面をオフにするだけの最小のアプリ
- [DefaultBrowserSwitcher](https://github.com/masamasa1029/DefaultBrowserSwitcher) — デフォルトブラウザを画面とクイック設定タイルで切り替えるアプリ（rootまたはShizukuが必要）

### Windows ツール

- [QrScreenScan](https://github.com/masamasa1029/QrScreenScan) — 画面上のQRコードとバーコードを範囲選択して読み取るユーティリティ
- [WakeDeck](https://github.com/masamasa1029/WakeDeck) — Wake-on-LAN と SSH で自宅サーバーの電源を操作するアプリ

### OpenWrt / ネットワーク

- [OpenWrt-MAPE-map-sh](https://github.com/masamasa1029/OpenWrt-MAPE-map-sh) — MAP-E の割り当てポートを全範囲に分散させる map.sh（ニチバン問題対策）
- [OpenWrt-Internet-LED](https://github.com/masamasa1029/OpenWrt-Internet-LED) — インターネット不通を LED で知らせるスクリプト
- [OpenWrt-Iface-LED](https://github.com/masamasa1029/OpenWrt-Iface-LED) — インターフェース切断を LED で知らせるスクリプト
- [OpenWrt-WPS-BUTTON](https://github.com/masamasa1029/OpenWrt-WPS-BUTTON) — WPS ボタンに iperf3 の起動・終了と再起動を割り当てるスクリプト
- [SoftBankAirDHCP](https://github.com/masamasa1029/SoftBankAirDHCP) — SoftBank Air ターミナル4の管理画面に DHCP サーバの有効／無効設定を追加するユーザースクリプト

### ユーザースクリプト

- [TwitchScreenCommentScroller](https://github.com/masamasa1029/TwitchScreenCommentScroller) — Twitch のコメントを画面上に流す Tampermonkey スクリプト
- [YouTubeNicoCommentsDOM](https://github.com/masamasa1029/YouTubeNicoCommentsDOM) — YouTube ライブのチャットをニコニコ動画風に流す Tampermonkey スクリプト（DOM要素+Web Animations APIで滑らか）
- [KickCommentScrollNew](https://github.com/masamasa1029/KickCommentScrollNew) — Kick のライブチャットをニコニコ動画風に流す Tampermonkey スクリプト（エモート対応）

### 自宅サーバー / 録画

- [denpa-wake](https://github.com/masamasa1029/denpa-wake) — denpa の録画予約に合わせて PC を電源オフ状態から RTC アラームで起こす仕組み
- [CutCmLossless](https://github.com/masamasa1029/CutCmLossless) — チャプター名「CM」の区間を無劣化で取り除くスクリプト（mkvmerge + ffmpeg）

## 方針

- 小さなツールは最小構成で、広告・履歴・クラウドなし、権限と通信は必要な分だけ
- 自分で使うものを作り、実機で確認してから公開する
