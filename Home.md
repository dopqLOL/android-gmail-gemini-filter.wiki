# Android Gmail Gemini Filter アプリ開発ドキュメントへようこそ！

このドキュメントは、Androidアプリ「Android Gmail Gemini Filter」がどのようなもので、どのように作られているのかを、プログラミングの経験がない方にも分かりやすく説明するためのものです。

## 1. このアプリについて (概要)

「Android Gmail Gemini Filter」は、たくさんのGmailメールの中から、**AI(人工知能)の力を使って「これは重要そうだ！」というメールを見つけ出し、効率的にメールを管理するお手伝いをする**ことを目指して開発中のAndroidスマートフォン向けアプリです。（現在はまだ試作段階です。）

**主な機能のイメージ:**

* いつもお使いのGoogleアカウントで、安全にアプリにログインできます。
* あなたのGmail受信トレイからメールを読み込みます。
* Googleの最新AI技術「Gemini API」が、メールの内容を分析して、そのメールがあなたにとってどれくらい重要かを判断します。
* アプリの画面には、メールが一覧で表示され、特に重要と判断されたメールは目立つように表示される予定です。
* 「重要なメールだけを見たい！」という時には、ボタン一つで絞り込み表示ができるようになることを目指しています。

このアプリを使うことで、毎日たくさんのメールに目を通す時間を少しでも減らし、大切な情報を見逃さないようにしたいと考えています。

## 2. このドキュメントの読み方

このドキュメントは、いくつかのページに分かれています。各ページでは、アプリの特定の画面や、アプリを動かすために作られたプログラムの部品（ファイル）について説明しています。

* **専門用語はなるべく避けて説明します**: プログラミングの専門知識がない方でも理解しやすいように、できるだけ日常的な言葉や例えを使って説明します。もし分からない言葉が出てきたら、遠慮なく質問してください。
* **図やスクリーンショットも活用します**: 文字だけでは分かりにくい部分は、図や実際のアプリ画面の画像（スクリーンショット）を使いながら説明する予定です。
* **「ファイルの役割」と「主要なコードの説明」**: 各プログラムファイルの説明ページでは、まずそのファイルがアプリ全体の中でどんな仕事をしているのか（役割）を説明し、次にその中でも特に重要な部分のコード（プログラムの命令文）を抜粋して、何をしているのかを解説します。コードの全てを理解する必要はありません。「なんとなくこんなことをしているんだな」と感じていただければ十分です。

まずは下の「目次」から、興味のあるページを選んで読んでみてください。

## 3. アプリの基本的な仕組み (アーキテクチャ概要図)

このアプリがどのような部品から成り立っていて、それらがどのように連携しているかを大まかに示した図です。

flowchart TD
    %% ダークモードベースのスクリーンショットに合わせたデザイン
    
    USER(["ユーザー操作"]) --> MAIN["MainActivity"]
    
    %% UI層の定義と内部の接続
    subgraph ui ["UI層 (画面と操作)"]
        MAIN --> NAV["AppNavigation"]
        NAV --> LOGIN["LoginScreen"]
        NAV --> LIST["MailListScreen"] 
        NAV --> DETAIL["MailDetailScreen"]
    end
    
    %% UI層からViewModel層への接続
    LOGIN --> LOGIN_VM["LoginViewModel"]
    LIST --> LIST_VM["MailListViewModel"]
    DETAIL --> DETAIL_VM["MailDetailViewModel"]
    
    %% ViewModel層の定義
    subgraph vm ["ViewModel層 (画面の裏方処理)"]
        LOGIN_VM
        LIST_VM
        DETAIL_VM
    end
    
    %% ViewModel層からデータ層への接続
    LOGIN_VM --> REPO["MailRepository"]
    LIST_VM --> REPO
    DETAIL_VM --> REPO
    
    %% データ層の定義と内部の接続
    subgraph data ["データ層 (情報の管理と提供)"]
        REPO --> MOCK["MockMailRepositoryImpl"]
        MOCK --> ITEM["MailItem データ"]
        MOCK --> MAIL_DETAIL["MailDetail データ"]
    end
    
    %% ノードスタイル
    style USER fill:#1e293b,stroke:#334155,color:white,stroke-width:1px
    style MAIN fill:#1e293b,stroke:#334155,color:white,stroke-width:1px
    style NAV fill:#0ea5e9,stroke:#0284c7,color:white,stroke-width:1px
    style LOGIN fill:#94a3b8,stroke:#64748b,color:#1e293b,stroke-width:1px
    style LIST fill:#94a3b8,stroke:#64748b,color:#1e293b,stroke-width:1px
    style DETAIL fill:#94a3b8,stroke:#64748b,color:#1e293b,stroke-width:1px
    style LOGIN_VM fill:#10b981,stroke:#059669,color:white,stroke-width:1px
    style LIST_VM fill:#10b981,stroke:#059669,color:white,stroke-width:1px
    style DETAIL_VM fill:#10b981,stroke:#059669,color:white,stroke-width:1px
    style REPO fill:#f97316,stroke:#ea580c,color:white,stroke-width:1px
    style MOCK fill:#facc15,stroke:#eab308,color:#1e293b,stroke-width:1px
    style ITEM fill:#fde047,stroke:#facc15,color:#1e293b,stroke-width:1px %% ITEMのfillを修正
    style MAIL_DETAIL fill:#fde047,stroke:#facc15,color:#1e293b,stroke-width:1px %% MAIL_DETAILのスタイルを追加

**図の説明:**

* **ユーザー操作**: あなたがアプリ画面をタップしたりすることです。
* **MainActivity**: アプリの入口です。ここから全てが始まります。
* **AppNavigation**: 画面から画面への道案内をします。
* **Screens (LoginScreenなど)**: あなたが直接目にする画面です。
* **ViewModels (LoginViewModelなど)**: 各画面の裏で、表示する情報を準備したり、操作に対する処理を行ったりします。
* **MailRepository**: メールに関する情報（一覧や詳細）をViewModelに提供する役割です。「こんな情報が欲しい」と頼まれると、適切な場所から取ってきます。
* **MockMailRepositoryImpl**: `MailRepository`の実際の作業員の一人で、今は開発用に偽物のメールデータ（ダミーデータ）を返します。
* **MailItem/MailDetail データ**: メールの情報そのものです。

## 4. 目次 (詳細版)

このドキュメントは、以下のページで構成されています。リンクをクリックすると、各説明ページに移動できます。

1.  **Home (このページ)**
2.  **アプリの全体構成と主要な仕組み**
    * [MainActivity.kt の説明](./MainActivity.md) - アプリ起動時の入口、画面の土台設定
    * [GmailApp.kt の説明](./AppModule.md#gmailappkt-applicationクラス) - アプリ全体の初期化、Hiltの起点
    * [AppNavigation.kt の説明](./AppNavigation.md) - 画面間の移動ルート定義・管理
    * [DI (Hilt) の仕組み (AppModule.kt の説明)](./AppModule.md#appmodulekt-hiltモジュール) - 必要な部品をアプリ全体で使えるように準備・管理
3.  **UI層 (ユーザーが見て操作する部分)**
    * **画面 (Screens)**
        * [LoginScreen.kt の説明](./LoginScreen.md) - ログイン画面の見た目と操作
        * [MailListScreen.kt の説明](./MailListScreen.md) - メール一覧画面の見た目と操作
        * [MailDetailScreen.kt の説明](./MailDetailScreen.md) - メール詳細画面の見た目と操作
    * **ViewModel (各画面の頭脳)**
        * [LoginViewModel.kt の説明](./LoginViewModel.md) - ログイン画面のデータ処理・ロジック担当
        * [MailListViewModel.kt の説明](./MailListViewModel.md) - メール一覧画面のデータ処理・ロジック担当
        * [MailDetailViewModel.kt の説明](./MailDetailViewModel.md) - メール詳細画面のデータ処理・ロジック担当
    * **UI用データモデル (UI Model)**
        * [MailItem.kt の説明](./MailItem.md) - メール一覧に表示する1件のメール情報の形式定義
        * [MailDetail.kt (ui/model) の説明](./MailDetail_data.md) - メール詳細画面に表示するメール情報の形式定義
    * **テーマ (Theme)**
        * [Color.kt の説明](./Color.md) (準備中) - アプリで使う色の定義
        * [Theme.kt の説明](./Theme.md) (準備中) - アプリ全体のデザインテーマ設定
        * [Type.kt の説明](./Type.md) (準備中) - アプリで使う文字フォントやスタイルの定義
4.  **データ層 (メール情報の管理・取得)**
    * **リポジトリ (Repository)**
        * [MailRepository.kt の説明](./MailRepository.md#mailrepositorykt-インターフェース) - メールデータ操作のルール定義 (契約書)
        * [MockMailRepositoryImpl.kt の説明](./MailRepository.md#mockmailrepositoryimplkt-モック実装) - 開発用ダミーメールデータを提供する仮実装
    * **データソース (DataSource)**
        * [DummyData.kt の説明](./DummyData.md) (準備中) - `MockMailRepositoryImpl` が使う仮のメールデータ
5.  **ビルドと実行方法** (準備中) - このアプリの試作品を動かしてみるための手順
6.  **その他**
    * 画面遷移図 (Mermaid版) (準備中) - より詳細な画面遷移を示す図
    * 今後の課題 (準備中) - これから追加したい機能や改善点
    * 用語集 (準備中) - このドキュメントで使われる少し難しい言葉の説明

---

このドキュメントが、アプリ開発の理解の一助となれば幸いです。














































































































































































