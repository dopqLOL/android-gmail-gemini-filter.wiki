# MainActivity.kt の説明

`MainActivity.kt` は、Androidアプリが起動したときに一番最初に動くプログラムが書かれているファイルです。家で例えるなら、玄関のようなものです。ここからアプリの様々な画面へ移動していきます。

## ファイルの役割

このファイルは、アプリのメイン画面（最初に表示される画面）の土台を設定し、ユーザーがアプリを操作できるように準備する役割を持っています。具体的には、以下のようなことをしています。

1.  **アプリのテーマ設定**: アプリ全体の見た目（色や文字のスタイルなど）を統一します。今回は黒を基調としたダークテーマが設定されています。
2.  **画面の表示準備**: Jetpack Composeという仕組みを使って、アプリの画面部品（ボタンやテキストなど）を組み立てる準備をします。
3.  **画面遷移の管理**: `AppNavigation` という別のプログラム部品を呼び出して、どの画面を最初に表示するか、画面同士がどう繋がっているかを管理させます。

## 主要なコードの説明

```kotlin
package com.github.dopqlol.androidgmailgeminifilter
import dagger.hilt.android.AndroidEntryPoint // Hilt (DIライブラリ) を使うためのおまじない

import android.os.Bundle // Androidアプリの基本的な部品
import androidx.activity.ComponentActivity // 画面を持つActivityの基本クラス
import androidx.activity.compose.setContent // Jetpack Composeを使うためのおまじない
import androidx.activity.enableEdgeToEdge // 画面の端から端まで表示領域を広げる設定
import androidx.compose.foundation.layout.fillMaxSize // 画面いっぱいに広げるための部品
import androidx.compose.foundation.layout.padding // 余白を設定するための部品
import androidx.compose.material3.Scaffold // 画面の基本的な骨組みを作る部品
import androidx.compose.material3.Text // 文字を表示する部品
import androidx.compose.runtime.Composable // Jetpack Composeの特別な関数であることを示すおまじない
import androidx.compose.ui.Modifier // 見た目や動作を調整するための部品
import androidx.compose.ui.tooling.preview.Preview // Android Studioでプレビュー表示するためのおまじない
import com.github.dopqlol.androidgmailgeminifilter.ui.theme.AppTheme // アプリのテーマ
import com.github.dopqlol.androidgmailgeminifilter.navigation.AppNavigation // 画面遷移を管理する部品

@AndroidEntryPoint // Hilt (DIライブラリ) を使うためのおまじない
class MainActivity : ComponentActivity() { // ComponentActivityを継承してMainActivityクラスを作成
    override fun onCreate(savedInstanceState: Bundle?) { // アプリ起動時に一度だけ呼ばれる関数
        super.onCreate(savedInstanceState) // 親クラスのonCreateを呼び出すお決まりの処理
        enableEdgeToEdge() // 画面の表示領域を広げる
        setContent { // Jetpack Composeで画面を描画するブロック
            AppTheme { // アプリのテーマを適用
                // Scaffoldは画面の基本的なレイアウト部品（ヘッダー、フッター、コンテンツ領域など）を提供
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding -> // 画面いっぱいに広げ、内側の余白情報を取得
                    // AppNavigationを呼び出して、画面遷移の仕組みを動かす
                    // innerPaddingは、Scaffoldが確保した領域の内側にコンテンツを配置するための情報
                    AppNavigation(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

// 以下はプレビュー用のコード（アプリの動作には直接関係ありません）
// 色チェック用
@Composable
fun DarkThemeShowcase(modifier: Modifier = Modifier) {
    // ... (省略) ...
}

@Preview(showBackground = true)
@Composable
fun DarkThemeShowcasePreview() {
    AppTheme {
        DarkThemeShowcase()
    }
}
```

### クラス: `MainActivity`

* **役割**: アプリが起動したときに最初に実行されるメインの活動場所（Activity）です。
* **継承**: `ComponentActivity` を継承しています。これは、Jetpack Composeを使ってUIを構築するための基本的なActivityクラスです。
* **アノテーション**:
    * `@AndroidEntryPoint`: これは「Hilt」というライブラリを使用するための目印です。Hiltは、アプリ内で必要な部品（オブジェクト）を適切な場所に提供する（依存性注入）のを助けてくれます。この目印が付いていることで、Hiltがこの`MainActivity`で必要な部品を準備できるようになります。

### 関数: `onCreate`

* **役割**: `MainActivity` が作成されたとき（通常はアプリ起動時）に、一番最初に呼び出される関数です。ここで行う初期設定が、アプリの動作の基礎となります。
* **引数**:
    * `savedInstanceState: Bundle?`: アプリが以前に終了したときの状態が保存されていれば、それを受け取ります。例えば、画面を回転させたときなどに、元の状態を復元するのに使われます。`?` は「値がないかもしれない（nullかもしれない）」という意味です。
* **戻り値**: なし (`Unit` とも言いますが、通常は省略されます)。
* **中の処理**:
    1.  `super.onCreate(savedInstanceState)`: 親クラスである `ComponentActivity` の `onCreate` 関数を呼び出しています。これはお決まりの作法で、Activityとして正しく動作するために必要な初期化処理を行います。
    2.  `enableEdgeToEdge()`: Androidスマートフォンの画面の端から端までアプリの表示領域を広げるための設定です。これにより、ステータスバー（時間や電池残量が表示される部分）やナビゲーションバー（戻るボタンなどがある部分）の背後にもアプリのコンテンツを表示できるようになります。
    3.  `setContent { ... }`: Jetpack Composeを使って画面の見た目（UI）を定義するためのブロックです。この中に書かれたComposeの関数が実行されて、画面が描画されます。
    4.  `AppTheme { ... }`: アプリ全体に統一されたデザインテーマ（色、フォント、形など）を適用します。`ui.theme.Theme.kt` ファイルで定義されています。
    5.  `Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding -> ... }`: `Scaffold` は、Material Designの基本的な画面構造（トップバー、ボトムナビゲーション、フローティングアクションボタンなど）を簡単に作るための部品です。
        * `modifier = Modifier.fillMaxSize()`: `Scaffold` を画面いっぱいに広げる設定です。
        * `{ innerPadding -> ... }`: `Scaffold` がシステムUI（ステータスバーなど）と重ならないように、コンテンツを配置すべき領域のパディング情報（`innerPadding`）を提供します。
    6.  `AppNavigation(modifier = Modifier.padding(innerPadding))`: アプリ内の画面遷移を管理する `AppNavigation` という部品を呼び出しています。`modifier = Modifier.padding(innerPadding)` で、`Scaffold` から提供されたパディングを適用し、コンテンツがシステムUIに隠れないようにしています。

## まとめ

`MainActivity.kt` は、アプリの入口として、画面の初期設定やテーマの適用、そして画面遷移の仕組みの呼び出しという重要な役割を担っています。ここから、ユーザーはアプリの様々な機能へと進んでいくことになります。
