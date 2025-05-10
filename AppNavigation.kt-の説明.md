# AppNavigation.kt の説明

`AppNavigation.kt` ファイルは、アプリ内の画面と画面の間の「道しるべ」や「地図」のような役割を担っています。ユーザーがボタンをタップしたり、リストの項目を選んだりしたときに、どの画面に移動するかを定義・管理するのがこのファイルのお仕事です。

## ファイルの役割

このファイルは、Jetpack Navigation Componentという仕組みを使って、アプリ内の画面遷移を制御します。主な役割は以下の通りです。

1.  **画面ルートの定義**: アプリ内に存在する各画面に、固有の「名前（ルート）」を付けます。この名前を使って、どの画面に移動するかを指定します。
2.  **ナビゲーションホストの設定**: 実際に画面遷移が行われる場所（ナビゲーションホスト）を定義し、どの画面がどのルート名に対応するかを関連付けます。
3.  **画面遷移の実行**: `NavController` という「案内人」を使って、指定されたルート名（画面）へ移動させます。また、画面間で情報（例：選択したメールのIDなど）を渡すことも可能です。

## 主要なコードの説明

```kotlin
package com.github.dopqlol.androidgmailgeminifilter.navigation

import androidx.compose.runtime.Composable // Jetpack Composeの特別な関数であることを示すおまじない
import androidx.compose.ui.Modifier // 見た目や動作を調整するための部品
import androidx.navigation.NavHostController // 画面遷移を制御する「案内人」
import androidx.navigation.compose.NavHost // 画面遷移の「舞台」
import androidx.navigation.compose.composable // 画面とルート名を結びつける部品
import androidx.navigation.compose.rememberNavController // NavControllerを記憶・再利用する部品
import com.github.dopqlol.androidgmailgeminifilter.ui.screens.LoginScreen // ログイン画面
import com.github.dopqlol.androidgmailgeminifilter.ui.screens.MailListScreen // メール一覧画面
import com.github.dopqlol.androidgmailgeminifilter.ui.screens.MailDetailScreen // メール詳細画面
import androidx.navigation.NavType // 画面間で渡すデータの種類を指定する部品
import androidx.navigation.navArgument // 画面間で渡すデータの詳細設定をする部品

// 画面ルートを定義する sealed class
sealed class Screen(val route: String) {
    object Login : Screen("login") // ログイン画面のルート名は "login"
    object MailList : Screen("mailList") // メール一覧画面のルート名は "mailList"
    // メール詳細画面のルート名は "mailDetail/{mailId}"
    // {mailId} の部分は、実際のメールIDに置き換わる「変数」のようなもの
    object MailDetail : Screen("mailDetail/{mailId}") {
        // mailId を使って実際のルート文字列を生成する関数
        fun createRoute(mailId: String) = "mailDetail/$mailId"
    }
}

@Composable // この関数がJetpack ComposeのUI部品であることを示す
fun AppNavigation(modifier: Modifier = Modifier) {
    // NavControllerのインスタンスを作成・記憶する
    // このnavControllerが、画面遷移の指示を出す役割を持つ
    val navController = rememberNavController()

    // NavHost: 画面遷移のコンテナ。どの画面に遷移できるかを定義する
    // navController: どのNavControllerを使って遷移を制御するか
    // startDestination: アプリ起動時に最初に表示する画面のルート名
    NavHost(navController = navController, startDestination = Screen.Login.route, modifier = modifier) {
        // composable関数で、各画面のルートと、そのルートが呼ばれたときに表示するCompose関数を結びつける

        // "login" ルートが呼ばれた場合
        composable(Screen.Login.route) {
            // LoginScreen（ログイン画面のUI）を表示する
            // navControllerを渡すことで、LoginScreenからも画面遷移を指示できるようにする
            LoginScreen(navController = navController)
        }

        // "mailList" ルートが呼ばれた場合
        composable(Screen.MailList.route) {
            // MailListScreen（メール一覧画面のUI）を表示する
            MailListScreen(navController = navController)
        }

        // "mailDetail/{mailId}" ルートが呼ばれた場合
        composable(
            route = Screen.MailDetail.route, // ルートの定義
            // arguments: このルートが受け取る引数（パラメータ）のリストを定義
            arguments = listOf(navArgument("mailId") { type = NavType.StringType }) // "mailId" という名前の文字列型の引数を受け取る
        ) { backStackEntry -> // backStackEntry から引数などの情報を取得できる
            // MailDetailScreen（メール詳細画面のUI）を表示する
            // 本来は backStackEntry.arguments?.getString("mailId") でmailIdを取得し、
            // それをMailDetailScreenに渡して、該当するメールの詳細を表示する
            MailDetailScreen() // 現状はmailIdを渡していないが、将来的には渡す必要がある
        }
    }
}
```

### `sealed class Screen`

* **役割**: アプリ内の各画面への「道しるべ（ルート）」を、分かりやすく名前をつけて管理するための特別なクラスです。`sealed class` を使うと、このアプリに存在する画面の種類を明確に定義でき、間違いを防ぎやすくなります。
* **プロパティ**:
    * `route: String`: 各画面のルート名（文字列）を保持します。これが実際のナビゲーションで使われる識別子になります。
* **オブジェクト (各画面の定義)**:
    * `object Login : Screen("login")`: `Login` という名前でログイン画面を表し、そのルート名は `"login"` です。
    * `object MailList : Screen("mailList")`: `MailList` という名前でメール一覧画面を表し、そのルート名は `"mailList"` です。
    * `object MailDetail : Screen("mailDetail/{mailId}")`: `MailDetail` という名前でメール詳細画面を表します。
        * ルート名は `"mailDetail/{mailId}"` です。`{mailId}` の部分は「プレースホルダー」と呼ばれ、実際のメールID（例えば `"123"` や `"abc"` など）に置き換わります。これにより、特定のメールの詳細画面へ移動できます。
        * `fun createRoute(mailId: String) = "mailDetail/$mailId"`: この関数は、メールIDを受け取って、実際に遷移するための完全なルート文字列（例: `"mailDetail/123"`）を簡単に作成できるようにするためのものです。

### `@Composable fun AppNavigation`

* **役割**: アプリ全体の画面遷移の仕組みを定義し、管理するJetpack Compose関数です。
* **引数**:
    * `modifier: Modifier = Modifier`: このCompose関数の見た目や振る舞いを親から調整するためのものです。デフォルトは何も設定しない `Modifier` です。
* **中の処理**:
    1.  `val navController = rememberNavController()`: `navController` という名前の「案内人」を作成します。`rememberNavController()` を使うことで、画面が再描画されても同じ `navController` を使い続けられるようにします。この `navController` が、実際に「次の画面へ進め！」や「前の画面に戻れ！」といった指示を出します。
    2.  `NavHost(...) { ... }`: 画面遷移の「舞台」を設定します。
        * `navController = navController`: この `NavHost` がどの `navController` に従って動作するかを指定します。
        * `startDestination = Screen.Login.route`: アプリを起動したときに、最初に表示する画面のルート名を指定します。ここでは `Screen.Login.route` なので、ログイン画面が最初に表示されます。
        * `modifier = modifier`: 親から渡された `Modifier` を適用します。
        * `{ ... }`: このブロックの中に、各画面のルートと、そのルートが呼び出されたときに表示する実際の画面（Compose関数）を定義していきます。
    3.  `composable(route) { ComposableFun() }`: 特定のルート（画面の道しるべ）と、そのルートが選択されたときに表示するCompose関数（画面の見た目を作る関数）を結びつけます。
        * `composable(Screen.Login.route) { LoginScreen(navController = navController) }`:
            * `Screen.Login.route` (つまり `"login"`) というルートが指定されたら、`LoginScreen` を表示します。
            * `LoginScreen` に `navController` を渡すことで、ログイン画面からも「メール一覧画面へ進む」といった画面遷移の指示を出せるようにしています。
        * `composable(Screen.MailList.route) { MailListScreen(navController = navController) }`:
            * `"mailList"` というルートが指定されたら、`MailListScreen` を表示します。
        * `composable(route = Screen.MailDetail.route, arguments = listOf(navArgument("mailId") { type = NavType.StringType })) { backStackEntry -> MailDetailScreen() }`:
            * `Screen.MailDetail.route` (つまり `"mailDetail/{mailId}"`) というルートが指定されたら、`MailDetailScreen` を表示します。
            * `arguments = listOf(navArgument("mailId") { type = NavType.StringType })`: この画面は `"mailId"` という名前の引数を受け取ることを定義しています。そして、その引数の型は文字列 (`NavType.StringType`) であることも指定しています。
            * `backStackEntry -> ...`: `composable` ブロックの中では `backStackEntry` というものが使えます。これを通じて、渡された引数（この場合は `mailId`）を取得できます。
            * `MailDetailScreen()`: 本来であれば、ここで `backStackEntry.arguments?.getString("mailId")` のようにして `mailId` を取得し、それを `MailDetailScreen` に渡して、そのIDに対応するメールの詳細情報を表示するようにします。現在のコードではまだ `mailId` を詳細画面に渡す処理が完全には実装されていませんが、その準備がされています。

## 画面遷移の例

1.  アプリが起動すると、`startDestination` に指定された `Screen.Login.route` に基づいて `LoginScreen` が表示されます。
2.  ユーザーが `LoginScreen` の「Googleでサインイン」ボタンをタップします。
3.  `LoginScreen` 内のボタンの `onClick` 処理で `navController.navigate(Screen.MailList.route)` が呼び出されます。
4.  `navController` は `NavHost` に対して、「`Screen.MailList.route`（つまり `"mailList"`）に遷移せよ」と指示します。
5.  `NavHost` は定義に従って `MailListScreen` を表示します。
6.  ユーザーが `MailListScreen` で特定のメールアイテムをタップします。
7.  `MailListScreen` 内のアイテムの `onClick` 処理で、例えば `navController.navigate(Screen.MailDetail.createRoute("someMailId123"))` のように、選択されたメールのIDを含んだルートが呼び出されます。
8.  `navController` は `NavHost` に対して、「`mailDetail/someMailId123` に遷移せよ」と指示します。
9.  `NavHost` は、`"mailDetail/{mailId}"` のルート定義に合致すると判断し、`MailDetailScreen` を表示します。このとき、`mailId` として `"someMailId123"` が渡されます。

## まとめ

`AppNavigation.kt` は、アプリ内の画面構成と画面間の移動ルールを定義する中心的なファイルです。`Screen` オブジェクトで各画面の「住所」を決め、`NavHost` と `composable` を使って、どの住所にどの画面を表示するかをマッピングし、`NavController` を使って実際に画面を切り替えます。これにより、整理された形で画面遷移を実装できます。
