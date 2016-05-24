## やったこと
* iOS の Cocoa フレームワーク概論 + Carthage
* iOS での Web API の叩き方
  * `NSURLSession` と Alamofire の動作・使い方
  * API クライアントの設計
    * HogeViewController は HogeManager を通して HogeEntity を得る
    * HogeManager は HogeSession を使って API を叩く
    * HogeEntity は DB 上のデータレコード1件、ロジックはあまり持たない
* JSON のパース (Mapper, SwiftyJSON)
* iOS の UIKit に関する話
  * Storyboard
    * 基本的な使い方を勉強
    * [AutoLayout](https://developer.apple.com/videos/play/wwdc2015/218/)
  * UITableView
    * DataSource で表示する内容を流し込む
    * イベントを Delegate でハンドル
* iOS での非同期処理
  * [GCD](https://github.com/mixi-inc/iOSTraining/wiki/8.2-Grand-Central-Dispatch) を使いましょう

## 悩んだところ
* API クライアントの設計について
  * ソースコード読んで勉強する
  * [APIKit](https://github.com/ishkawa/APIKit) とか
* Swift 自体の syntax に慣れていない
  * たくさん読み書きする
  * Swifty に書けるようになりましょう
* ワークフロー
  * コミットし忘れ、雑なコミットメッセージ、日報出し忘れ
  * 日報になるようなコミットを出しましょう

## 次やること
* **テスト**
* 非同期処理、マルチスレッド周り
  * GCD 使いましょう
* リソースへのアクセス (電話帳、カメラ、ローカルの DB など)
* 複雑なアプリ (view, UserDefaults, バックグラウンド処理、通知など)
  * カスタム view
  * デバイスの回転
* KVO, Rx
* アニメーション
* 言語自体
  * Closure / Blocks
* プロファイラ、デバッグ周り
  * main スレッドで無駄な処理が走っていないか、とか
