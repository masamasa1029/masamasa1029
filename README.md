# masamasa1029

C# を中心に業務アプリ開発をしているエンジニアです。趣味では、小さくて目的のはっきりしたツールを作るのが好きです。Android アプリ、Windows ツール、ブラウザのユーザースクリプト、自宅サーバーまわりの仕組みなどを公開しています。

関心分野: C# / JavaScript / TypeScript / Android / カスタムROM / OpenWrt / ネットワーク / 自宅サーバー / セルフホスト / ライブ配信のコメント表示

## 作っているもの

### Android アプリ

- [AdbToggle](https://github.com/masamasa1029/AdbToggle) — USBデバッグの有効・無効を画面とクイック設定タイルから切り替えるアプリ（root必須）
- [AnimScaleTuner](https://github.com/masamasa1029/AnimScaleTuner) — アニメーション倍率3種を0.00〜1.00倍まで0.01刻みで設定する小さなアプリ（権限をadbで一度付与すればroot不要）
- [DefaultBrowserSwitcher](https://github.com/masamasa1029/DefaultBrowserSwitcher) — デフォルトブラウザを画面で切り替え、クイック設定タイルやウィジェットで巡回できるアプリ（rootまたはShizukuが必要）
- [QrTextGen](https://github.com/masamasa1029/QrTextGen) — テキストからQRコードを生成するだけの最小のアプリ（権限なし、クイック設定タイル対応）
- [QrTextScan](https://github.com/masamasa1029/QrTextScan) — QRコードとバーコードを読み取るだけの最小のアプリ（権限はカメラだけ、クイック設定タイル対応）
- [RefreshRateTuner](https://github.com/masamasa1029/RefreshRateTuner) — 画面リフレッシュレートの上限・下限をスライダーで設定するアプリ（rootまたはShizukuが必要）
- [ScreenOffAssist](https://github.com/masamasa1029/ScreenOffAssist) — ホームボタン長押し（アシスト）で画面をオフにするだけの最小のアプリ（指紋解除を維持）

### Windows / Web ツール

- [KickCommentViewerTauri](https://github.com/masamasa1029/KickCommentViewerTauri) — Kick のコメント表示画面。Windows exe版（Tauri / Rust + WebView2）と、ブラウザでそのまま使える [Web版](https://masamasa1029.github.io/KickCommentViewerTauri/) がある。読み上げ、Bot非表示、滑らかスクロールなど
- [TwitchCommentViewer](https://github.com/masamasa1029/TwitchCommentViewer) — Twitch のコメント表示画面。Windows exe版（Tauri / Rust + WebView2）と、ブラウザでそのまま使える [Web版](https://masamasa1029.github.io/TwitchCommentViewer/) がある。匿名IRC取得、7TV / BetterTTV / FrankerFaceZ エモート対応、読み上げ、Bot非表示など
- [QrScreenScan](https://github.com/masamasa1029/QrScreenScan) — 画面上のQRコードとバーコードを範囲選択して読み取るユーティリティ
- [WakeDeck](https://github.com/masamasa1029/WakeDeck) — Wake-on-LAN と SSH で自宅サーバーの電源を操作するアプリ

### ユーザースクリプト

- [KickCommentScrollApi](https://github.com/masamasa1029/KickCommentScrollApi) — Kick のライブ・アーカイブのコメントを、API取得でニコニコ風に動画上へ流す Tampermonkey スクリプト。チャット欄を閉じていても流れる
- [KickCommentScrollNew](https://github.com/masamasa1029/KickCommentScrollNew) — Kick のライブチャットをニコニコ動画風に動画上へ流す Tampermonkey スクリプト（Canvas描画、エモート対応）
- [TwitchCommentScrollApi](https://github.com/masamasa1029/TwitchCommentScrollApi) — Twitch のライブ・アーカイブのコメントを、匿名IRC取得でニコニコ風に動画上へ流す Tampermonkey スクリプト（7TV / BetterTTV / FrankerFaceZ エモート対応）
- [KickCommentOverlay](https://github.com/masamasa1029/KickCommentOverlay) — Kick のライブ・アーカイブのコメントを、動画の左端・右端に縦リストで重ねて表示する Tampermonkey スクリプト（Pusher取得、背景・文字の不透明度を別々に設定可能）
- [TwitchCommentOverlay](https://github.com/masamasa1029/TwitchCommentOverlay) — Twitch のライブ・アーカイブのコメントを、動画の左端・右端に縦リストで重ねて表示する Tampermonkey スクリプト（匿名IRC取得、背景・文字の不透明度を別々に設定可能）
- [TwitchScreenCommentScroller](https://github.com/masamasa1029/TwitchScreenCommentScroller) — Twitch のコメントを画面上に流す Tampermonkey スクリプト
- [YouTubeNicoCommentsDOM](https://github.com/masamasa1029/YouTubeNicoCommentsDOM) — YouTube ライブのチャットをニコニコ動画風に流す Tampermonkey スクリプト（DOM要素+Web Animations APIで滑らか）
- [SoftBankAirDHCP](https://github.com/masamasa1029/SoftBankAirDHCP) — SoftBank Air ターミナル4の管理画面に DHCP サーバの有効／無効設定を追加するユーザースクリプト

### OpenWrt / ネットワーク

- [OpenWrt-MAPE-map-sh](https://github.com/masamasa1029/OpenWrt-MAPE-map-sh) — MAP-E の割り当てポートを全範囲に分散させる map.sh（ニチバン問題対策）
- [OpenWrt-PPPoE-port-usage](https://github.com/masamasa1029/OpenWrt-PPPoE-port-usage) — PPPoE 接続の使用中送信元ポート数をプロトコル別に表示するスクリプト
- [OpenWrt-Internet-LED](https://github.com/masamasa1029/OpenWrt-Internet-LED) — インターネット不通を LED で知らせるスクリプト
- [OpenWrt-Iface-LED](https://github.com/masamasa1029/OpenWrt-Iface-LED) — インターフェース切断を LED で知らせるスクリプト
- [OpenWrt-WPS-BUTTON](https://github.com/masamasa1029/OpenWrt-WPS-BUTTON) — WPS ボタンに iperf3 の起動・終了と再起動を割り当てるスクリプト

### 自宅サーバー / 録画

- [denpa-wake](https://github.com/masamasa1029/denpa-wake) — denpa の録画予約に合わせて PC を電源オフ状態から RTC アラームで起こし、録画後に電源オフと次回予約の仕込みまで行う仕組み。denpa の更新も画面からできる
- [CutCmLossless](https://github.com/masamasa1029/CutCmLossless) — チャプター名「CM」の区間を無劣化で取り除くスクリプト（mkvmerge + ffmpeg、Windows / Ubuntu 共通）

## 方針

- 小さなツールは最小構成で、広告・履歴・クラウドなし、権限と通信は必要な分だけ
- サーバー無しで済むものはクライアント完結にし、常駐プロセスを増やさない
- 自分で使うものを作り、実機で確認してから公開する
- 非公式APIを使うものは、その旨を明記する。仕様変更で動かなくなることがある
