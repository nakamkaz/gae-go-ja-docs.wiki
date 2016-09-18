https://cloud.google.com/appengine/docs/go/quickstart

# Go App Engine Standard Environmentのクイックスタート

このクイックスタートでは短いメッセージを表示する小さな App Engineアプリケーションを作成する方法を示します。

## 始める前に

このサンプルを動かす前にApp Engine SDK for Goをダウンロードする必要があります: 

## Hello World app のダウンロード

私たちはシンプルな Hello World app for Goを作成済みなので、あなたはすぐに Google Cloud Platformへアプリのデプロイをできると感じることができるでしょう。これらのステップに従って Hello World をあなたのローカルマシンにダウンロードしてください。

 1. Hello World サンプルアプリのリポジトリをあなたのPCの `helloworld` ディレクトリ内にクローンします。
 
 `git clone -b part1-helloworld https://github.com/GoogleCloudPlatform/appengine-guestbook-go.git helloworld`

 2. サンプルコードを含むディレクトリへ移動します。
 `cd helloworld`

 あるいは、zip形式で[サンプルをダウンロード](https://github.com/GoogleCloudPlatform/appengine-guestbook-go/archive/part1-helloworld.zip)することもできます。`helloworld` ディレクトリに展開します。

## このアプリケーションを試す

開発用Webサーバーを使ってこのアプリケーションをテストします。開発用WebサーバーはApp Engine SDKと一緒に含まれます。

 1. `helloworld`へのパスを指定し、次のようにコマンドを実行してアプリをコンパイルし開発用Webサーバーを起動します。
  
  `/path/to/go_appengine/goapp serve helloworld/`

  PATH環境変数に `/path/to/go_appengine/` を含めていればこの指定は省くことができます。`helloworld` をカレントディレクトリにしていればこの指定も省略できます。
  今、Webサーバーは8080番ポートでリスンして動作しています。

 2. ブラウザで http://localhost:8080 を訪れてこのアプリを見てみましょう

## 変化を与えてみる

開発用Webサーバーはあなたのプロジェクトのファイルの中の変更をウォッチします。あなたはソースファイルを更新すればサーバーはそれらを再コンパイルしローカルアプリを再実行します。 再起動のために `goapp` を叩く必要はありません。

  1.  今からそれを試します: Webサーバーを走らせたまま、`hello.go` を編集して`Hello, world!`を別の何かに書き換えます。

  2. http://localhost:8080 をリロードして変化を確認します。

## アプリケーションをデプロイする

 あなたのアプリケーションをApp Engineへデプロイするにはプロジェクトを登録してプロジェクトIDを作成する必要があります。これによりアプリのURLが決まります。

 1. Cloud Platform Consoleにて プロジェクト のページへ移動して プロジェクトを作成 を選ぶか既存のプロジェクトを選択します。
 2. そのプロジェクトIDをメモします。
 3. 次のコマンドを実行してGoogle App Engineへアプリをアップロードします。この操作によりブラウザのウインドウが開き、お使いのGoogleアカウントを使ったサインインが求められます。`-A`オプションでプロジェクトIDを指定します。`-V`オプションを使うとバージョン名を指定できます。
 `appcfg.py -A <YOUR_PROJECT_ID> -V v1 update myapp/`
 4. あなたのアプリケーションは 展開され、`http://<YOUR_PROJECT_ID>.appspot.com`にてリクエストを待ち受けるでしょう。

おめでとうございます！あなたはこのクイックスタートを完了しました。

## クリーンアップ

 このクイックスタートで使用されたリソースに対するGoogle Cloud Platformアカウントへの費用負担を避けるために次の手順を実施します。
  1. [Cloud Platform Console](https://console.cloud.google.com/project?_ga=1.154497021.456277899.1459610586) へ移動します。
  2. 停止したいプロジェクトの隣のゴミ箱アイコンをクリックします。このプロジェクトが削除のためにスケジュールされます。

## 次にすること

### Hello World コードレビュー
  Hellow World はもっともシンプルなAppEngine用アプリです。これは1つのモジュールのみ含んでおり、1つのバージョンだけをもっており、コードはすべてアプリのルートディレクトリにあります。このセクションではこのアプリファイルを詳細に説明します。

  --- hello.go

このGoパッケージは全てのリクエストに対して`Hello, world!`というメッセージを含む応答を返します。

[https://github.com/GoogleCloudPlatform/appengine-guestbook-go/blob/part1-helloworld/hello.go](https://github.com/GoogleCloudPlatform/appengine-guestbook-go/blob/part1-helloworld/hello.go)

 __メモ__: スタンドアロンのGoプログラムを書くときは、パッケージはmainとするでしょう。このGo App Engine Runtimeは特別なmainパッケージを提供し、HTTPハンドラーのコードを選択したパッケージ（今回のケースでは helloパッケージ）に配置するのがよいでしょう。 

  ---  app.yaml

 設定ファイル`app.yaml`は App Engineサービスにたいしてどのランタイムを使うのか、と、どのURLがGoプログラムによってハンドルされるべきかを教えます。
[https://github.com/GoogleCloudPlatform/appengine-guestbook-go/blob/part1-helloworld/app.yaml](https://github.com/GoogleCloudPlatform/appengine-guestbook-go/blob/part1-helloworld/app.yaml)

- このコードは `go` ランタイム環境、APIバージョンは`go1`で 動きます。
- すべてのリクエストのURLは正規表現`/.*`(全てのURL)はGoプログラムによって処理されます。`_go_app`の値は開発用Webサーバーによって認識される魔法の文字列です。これは本番AppEngineサーバーでは無視されます。

 __メモ__: Go SDKはPythonやJavaのAppEngine SDKとは異なっています。1つのアプリ向けの全てのGoパッケージは単一の実行ファイルにビルドされ、リクエストディスパッチはGoプログラム自身によってハンドルされます。これがこのアプリケーションが http.HandleFuncをコールする理由です。 http.HandleFunc内部で__init__ファンクションを呼び出し私たちの__handler__ と Web root("__/__")と関連付けます。しかしながら、静的なファイルを提供するあるいは特別なパーミッションを要求するパスの設定のためにはapp.yamlファイルを使うでしょう。


このファイルの文法は[YAML](http://www.yaml.org/)です。設定ファイルのオプションの完全なリストについては [Go Application Configuration](https://cloud.google.com/appengine/docs/go/config/appconfig)のページを見てください。

# プラットフォーム全体について学ぶ
省略

# もっとApp Engine スタンダード 環境について学ぶ
省略

https://cloud.google.com/appengine/docs/go/quickstart
