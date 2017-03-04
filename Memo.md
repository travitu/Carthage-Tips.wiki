## Carthage
https://github.com/Carthage/Carthage

### Feature
依存性管理、ビルドはやってくれるがプロジェクトへの組み込みは自分でやる必要がある。
Cocoapodsはプロジェクトへの組み込みもやってくれる。
GitHubの開発メンバーが中心となって開発に参加している。

### Commands

* homebrewからインストール  
`$ brew install carthage`

* インストールしているcarthageのバージョン確認  
`$ carthage version`

* carthageをアップデートする  
`$ brew upgrade carthage`

* ライブラリのインストール  
`$ carthage update`  
`$ carthage update —platform ios`

* 特定のライブラリを指定してインストール、アップデート  
`$ carthage update ライブラリ名`  

* 特定のフレームワークの再ビルド  
`$ carthage build ライブラリ名`  

* Cartfileを生成  
対象プロジェクトのディレクトリに移動して  
`$ touch Cartfile`

### 利用するライブラリをCartfileに定義
* 詳細はここ
https://github.com/Carthage/Carthage/blob/master/Documentation/Artifacts.md#cartfile  

* GitHubに公開されているライブラリの場合  
`$ github "OwnerName/RepositoryName"`
* GitHub以外のサーバーの場合  
`$ git "https://hoge.com/hogehoge/hogehoge.git"`
* バージョン指定する場合  
`$ github "OwnerName/RepositoryName" >= 2.1.2`






#### 導入手順、参考記事
* http://qiita.com/ShinokiRyosei/items/9b856ebdec5379b6c631  
* http://konyu.hatenablog.com/entry/2016/05/20/192759  
* http://blog.dalt.me/1199  
* http://qiita.com/s-harada_i-enter/items/47295d653ef0cf34d540  
* http://jpmartha.hatenablog.jp/entry/2016/02/25/220739  
* http://tech.vasily.jp/entry/carthage  



#### Carthage対応ライブラリの作り方、その他参考
* http://qiita.com/morizotter/items/56658ed7920059beaa8e  
* https://blog.ymyzk.com/2015/10/carthage-and-bitcode/  
* https://realm.io/jp/news/swift-dependency-management-with-carthage/  
Carthageについて知りたいn個のこと
* https://www.slideshare.net/syoikeda/carthagen
* https://www.slideshare.net/syoikeda/iosframework


#### carthage archiuveの詳細について  
* http://ikesyo.hatenablog.com/entry/2016/02/04/143852    
`$ carthage build --no-skip-current`  
`$ carthage archive フレームワーク名  （複数フレームワーク指定可能） `  

ライブラリ側では、.frameworkをビルドするスキームを用意している必要がある。Schemeの設定をSharedにする。（例: ReactiveCocoa）
* http://blog.ishkawa.org/2014/11/20/1416489149/


#### bitcodeへ対応について  
* https://blog.ymyzk.com/2015/10/carthage-and-bitcode/  

#### gitignoreの設定内容とか
* http://qiita.com/s-harada_i-enter/items/47295d653ef0cf34d540


#### Carthage対応しているライブラリなど
* https://github.com/SVProgressHUD/SVProgressHUD
* https://github.com/Alamofire/Alamofire
* https://github.com/rs/SDWebImage
* https://github.com/onevcat/Kingfisher (SDWebImageみたいなやつ)
* https://github.com/realm/realm-cocoa
* https://github.com/stephencelis/SQLite.swift
* http://docs.aws.amazon.com/mobile/sdkforios/developerguide/setup-aws-sdk-for-ios.html



#### 特徴とか
* dynamic framework対応
* githubのreleaseタブへアップしてあるzipファイルから取得できる + 自前のgitサーバからも取得できる
* iOS8 以降対応
* インストール方法は３つ: pkgから、brewから、ソースから
* cocoapodsと併用可能