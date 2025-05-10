# LoginScreen.kt の説明 5/10更新

`LoginScreen.kt` ファイルは、ユーザーがアプリを使い始める際に表示される「ログイン画面」の見た目と振る舞いを定義しています。

## ファイルの役割

このファイルの主な役割は、ユーザーに対して「Googleでサインイン」するためのボタンを表示し、ボタンが押されたときの動作を処理することです。

1.  **UIの表示**: Jetpack Composeを使って、画面中央に「Googleでサインイン」ボタンを配置します。
2.  **ユーザー操作の受付**: ユーザーがボタンをタップする操作を受け付けます。
3.  **画面遷移のトリガー**: ボタンがタップされたら、次の画面（このアプリではメール一覧画面）へ移動するように `NavController` に指示を出します。
4.  **ViewModelとの連携**: `LoginViewModel` という、この画面専用のロジック（処理）を担当する部品と連携します。ボタンが押されたことをViewModelに伝え、ViewModelからの指示に従って動作します（将来的にログイン処理などをViewModelに実装する場合）。

## 主要なコードの説明

```kotlin
package com.github.dopqlol.androidgmailgeminifilter.ui.screens

import androidx.compose.foundation.layout.* // UI部品の配置やサイズ調整に使う
import androidx.compose.material3.Button // ボタン部品
import androidx.compose.material3.Text // 文字表示部品
import androidx.compose.runtime.Composable // Jetpack Composeの特別な関数であることを示す
import androidx.compose.ui.Alignment // UI部品の配置位置（中央寄せなど）を指定する
import androidx.compose.ui.Modifier // 見た目や動作を調整する
import androidx.compose.ui.tooling.preview.Preview // Android Studioでプレビュー表示するためのおまじない
import androidx.compose.ui.unit.dp // サイズの単位 (例: 16.dp)
import com.github.dopqlol.androidgmailgeminifilter.ui.theme.AppTheme // アプリのテーマ
import androidx.navigation.NavController // 画面遷移を制御する「案内人」
import androidx.navigation.compose.rememberNavController // NavControllerを記憶・再利用する部品
import com.github.dopqlol.androidgmailgeminifilter.navigation.Screen // 画面ルート定義
import androidx.hilt.navigation.compose.hiltViewModel // Hiltを使ってViewModelを取得する部品
import com.github.dopqlol.androidgmailgeminifilter.ui.viewmodels.LoginViewModel // この画面専用のViewModel

@Composable
fun LoginScreen(
    navController: NavController, // 画面遷移を指示するための「案内人」
    modifier: Modifier = Modifier, // 親から渡される見た目や動作の調整情報
    loginViewModel: LoginViewModel = hiltViewModel() // LoginViewModelのインスタンスを取得
) {
    // Columnは、中の部品を縦に並べるためのコンテナ
    Column(
        modifier = Modifier
            .fillMaxSize() // 画面いっぱいに広がるようにする
            .padding(16.dp), // 画面の端から16dpの内側に余白を作る
        verticalArrangement = Arrangement.Center, // 縦方向の中央に配置する
        horizontalAlignment = Alignment.CenterHorizontally // 横方向の中央に配置する
    ) {
        // Button部品を定義
        Button(onClick = {
            // ボタンがクリックされたときの処理
            loginViewModel.onSignInClicked() // ViewModelのonSignInClicked関数を呼び出す
            // Screen.MailList.route (メール一覧画面のルート) へ画面遷移するよう指示
            navController.navigate(Screen.MailList.route)
        }) {
            // ボタンの中に表示するテキスト
            Text("Googleでサインイン")
        }
    }
}

// Android Studioでこの画面のプレビューを表示するためのコード
@Preview(showBackground = true)
@Composable
fun LoginScreenPreview() {
    AppTheme { // アプリのテーマを適用してプレビュー
        // プレビュー用に仮のNavControllerを生成して渡す
        LoginScreen(navController = rememberNavController())
    }
}
```

### `@Composable fun LoginScreen`

* **役割**: ログイン画面全体のUI（ユーザーインターフェース）を構築し、ユーザーの操作に応じた処理を行うJetpack Compose関数です。
* **引数**:
    * `navController: NavController`: `AppNavigation.kt` から渡される画面遷移の「案内人」です。これを使って他の画面へ移動します。
    * `modifier: Modifier = Modifier`: この `LoginScreen` 自体の見た目や配置を親要素から調整するために使います。デフォルトは何も変更しない `Modifier` です。
    * `loginViewModel: LoginViewModel = hiltViewModel()`: この画面専用のロジックやデータを持つ `LoginViewModel` のインスタンスです。`hiltViewModel()` を使うことで、Hilt（DIライブラリ）が自動的に適切な `LoginViewModel` を用意してくれます。
* **中の処理**:
    1.  `Column(...) { ... }`: `Column` は、中に入れたUI部品（この場合はボタン）を縦方向に並べるためのレイアウト部品です。
        * `modifier = Modifier.fillMaxSize().padding(16.dp)`: `Column` を画面全体に広げ (`fillMaxSize()`)、その内側に16dpの余白 (`padding(16.dp)`) を設けています。
        * `verticalArrangement = Arrangement.Center`: `Column` の中の部品を、垂直方向（上下）の中央に配置します。
        * `horizontalAlignment = Alignment.CenterHorizontally`: `Column` の中の部品を、水平方向（左右）の中央に配置します。
        これらの設定により、ボタンが画面の真ん中に表示されます。
    2.  `Button(onClick = { ... }) { ... }`: ボタンを表示します。
        * `onClick = { ... }`: ボタンがクリックされたときに実行される処理を定義します。
            * `loginViewModel.onSignInClicked()`: `LoginViewModel` の `onSignInClicked` という関数を呼び出します。現時点ではこの関数はコンソールにメッセージを出すだけですが、将来的には実際のGoogleサインイン処理を開始するなどのロジックがここに入る可能性があります。
            * `navController.navigate(Screen.MailList.route)`: `navController` を使って、`Screen.MailList.route`（メール一覧画面のルート）へ画面遷移するよう指示します。これにより、ボタンを押すとメール一覧画面が表示されます。
        * `{ Text("Googleでサインイン") }`: ボタンのラベル（ボタン上に表示される文字）として「Googleでサインイン」というテキストを表示します。

### `@Preview @Composable fun LoginScreenPreview`

* **役割**: Android Studioのプレビュー機能で `LoginScreen` がどのように表示されるかを確認するためのコードです。アプリの実際の動作には影響しません。
* `AppTheme { ... }`: アプリのテーマを適用した状態でプレビューします。
* `LoginScreen(navController = rememberNavController())`: プレビュー用に、その場限りの `NavController` を作成して `LoginScreen` に渡しています。

## まとめ

`LoginScreen.kt` は、ユーザーが最初に目にする画面の一つであり、アプリへの入口となる「Googleでサインイン」ボタンを提供します。ボタンが押されると、`LoginViewModel` に通知しつつ、メール一覧画面へとユーザーを導きます。シンプルな画面ですが、ユーザー認証とアプリの主要機能への橋渡しという重要な役割を担っています。
