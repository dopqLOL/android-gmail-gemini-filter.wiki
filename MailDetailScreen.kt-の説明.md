# MailDetailScreen.kt の説明 5/10更新

`MailDetailScreen.kt` ファイルは、ユーザーがメール一覧画面で選択した特定のメールの詳細な内容（差出人、件名、本文など）を表示するための画面を定義しています。

## ファイルの役割

このファイルの主な役割は以下の通りです。

1.  **メール詳細情報の表示**: `MailDetailViewModel` から取得した特定のメールの詳細情報を画面に表示します。これには、差出人、件名、本文などが含まれます。
2.  **ViewModelとの連携**: `MailDetailViewModel` という、この画面専用のロジックやデータを担当する部品と連携します。ViewModelから表示すべきメールの詳細データを取得します。
3.  **ナビゲーション引数の処理**: メール一覧画面から遷移してくる際に渡される「メールID」を元に、ViewModelが適切なメールデータを準備できるようにします。（現在のコードではViewModelがこのIDを`SavedStateHandle`経由で受け取っています）

## 主要なコードの説明

```kotlin
package com.github.dopqlol.androidgmailgeminifilter.ui.screens

import androidx.compose.foundation.layout.* // UI部品の配置やサイズ調整に使う
import androidx.compose.material3.MaterialTheme // アプリのテーマ情報
import androidx.compose.material3.Text // 文字表示部品
import androidx.compose.runtime.Composable // Jetpack Composeの特別な関数であることを示す
import androidx.compose.ui.Modifier // 見た目や動作を調整する
import androidx.compose.ui.tooling.preview.Preview // Android Studioでプレビュー表示するため
import androidx.compose.ui.unit.dp // サイズの単位
import com.github.dopqlol.androidgmailgeminifilter.ui.theme.AppTheme // アプリのテーマ
import androidx.compose.runtime.collectAsState // StateFlowの値を監視するため
import androidx.compose.runtime.getValue // StateFlowの値を取り出すため
import androidx.hilt.navigation.compose.hiltViewModel // Hiltを使ってViewModelを取得する部品
import com.github.dopqlol.androidgmailgeminifilter.ui.viewmodels.MailDetailViewModel // この画面専用のViewModel
// import com.github.dopqlol.androidgmailgeminifilter.ui.model.MailDetail // MailDetailデータクラスはViewModel内で使われる

@Composable
fun MailDetailScreen(
    viewModel: MailDetailViewModel = hiltViewModel() // MailDetailViewModelのインスタンスを取得
) {
    // viewModel.mailDetail (StateFlow) の値を監視し、変更があれば画面を再描画する
    // mailDetailは MailDetail? 型 (MailDetail または null)
    val mailDetail by viewModel.mailDetail.collectAsState()

    // Columnは、中の部品を縦に並べるためのコンテナ
    Column(
        modifier = Modifier
            .fillMaxSize() // 画面いっぱいに広げる
            .padding(16.dp) // 画面の端から16dpの内側に余白を作る
    ) {
        // mailDetailがnullでない場合（つまり、データが読み込まれている場合）に詳細情報を表示
        if (mailDetail != null) {
            Text(
                text = "From: ${mailDetail!!.sender}", // 差出人を表示 (!! はmailDetailがnullでないことを保証)
                style = MaterialTheme.typography.titleLarge, // テキストスタイルをテーマから設定
                color = MaterialTheme.colorScheme.onBackground // 文字色をテーマから設定
            )
            Spacer(modifier = Modifier.height(8.dp)) // 8dpの縦方向の隙間を作る
            Text(
                text = "Subject: ${mailDetail!!.subject}", // 件名を表示
                style = MaterialTheme.typography.titleMedium,
                color = MaterialTheme.colorScheme.onBackground
            )
            Spacer(modifier = Modifier.height(16.dp)) // 16dpの縦方向の隙間を作る
            Text(
                text = mailDetail!!.body, // 本文を表示
                style = MaterialTheme.typography.bodyMedium,
                color = MaterialTheme.colorScheme.onBackground
            )
        } else {
            // mailDetailがnullの場合（データ読み込み中やエラーなど）の表示
            Text("Loading mail detail...") // 仮のローディングメッセージ
        }
    }
}

// プレビュー用のコード
@Preview(showBackground = true)
@Composable
fun MailDetailScreenPreview() {
    AppTheme {
        // プレビューでは実際のViewModelの動作（特にSavedStateHandleからのID取得）は期待できない
        // 必要に応じてプレビュー専用のダミーViewModelや固定データを渡すことを検討
        MailDetailScreen() // ViewModelはデフォルト引数でhiltViewModel()が使われる
    }
}
```

### `@Composable fun MailDetailScreen`

* **役割**: 選択されたメールの詳細情報を表示するUIを構築するJetpack Compose関数です。
* **引数**:
    * `viewModel: MailDetailViewModel = hiltViewModel()`: この画面のデータとロジックを管理する `MailDetailViewModel`。Hiltによって自動的にインスタンスが提供されます。このViewModelは、表示すべきメールのIDをナビゲーション引数（`SavedStateHandle`を通じて）から受け取り、対応するメールデータをリポジトリから取得する役割を持ちます。
* **中の処理**:
    1.  `val mailDetail by viewModel.mailDetail.collectAsState()`: `MailDetailViewModel` が公開している `mailDetail` という `StateFlow`（メール詳細データ、またはデータがない場合は `null` を持つ）を監視します。`mailDetail` の値が変わると、画面が再描画されます。
    2.  `Column(...) { ... }`: 画面の要素（差出人、件名、本文など）を縦に並べるためのレイアウト部品です。
        * `modifier = Modifier.fillMaxSize().padding(16.dp)`: `Column` を画面全体に広げ、内側に16dpの余白を設けます。
    3.  `if (mailDetail != null) { ... } else { ... }`: `mailDetail` の状態によって表示内容を切り替えます。
        * **`mailDetail != null` の場合 (データがある場合)**:
            * `Text(text = "From: ${mailDetail!!.sender}", ...)`: メールの差出人を表示します。`mailDetail!!` の `!!` は「この値は絶対に `null` ではない」とコンパイラに伝えるもので、`if` 文で `null` でないことを確認しているため安全に使えます。
            * `Spacer(modifier = Modifier.height(8.dp))`: テキスト間に縦方向のスペースを空けます。
            * `Text(text = "Subject: ${mailDetail!!.subject}", ...)`: メールの件名を表示します。
            * `Text(text = mailDetail!!.body, ...)`: メールの本文を表示します。
            * 各 `Text` には、`style`（文字の大きさや太さなど）と `color`（文字色）がアプリのテーマから設定されています。
        * **`else` の場合 (`mailDetail` が `null` の場合)**:
            * `Text("Loading mail detail...")`: データがまだ読み込まれていないか、何らかの理由で取得できなかった場合に、仮のローディングメッセージを表示します。将来的には、より詳細なローディング表示やエラー表示に置き換えることができます。

### `@Preview @Composable fun MailDetailScreenPreview`

* **役割**: Android Studioのプレビュー機能で `MailDetailScreen` がどのように表示されるかを確認するためのコードです。
* 注意点: `MailDetailViewModel` は内部で `SavedStateHandle` を使ってナビゲーション引数（メールID）を取得しようとします。プレビュー環境ではこの引数が渡されないため、ViewModelが期待通りに動作しない（`mailId` が `null` になる）可能性があります。プレビューで特定のメール詳細を正確に表示させたい場合は、プレビュー専用のダミーデータを持つViewModelを用意するか、`MailDetailScreen` に直接ダミーの `MailDetail` オブジェクトを渡すような工夫が必要になることがあります。

## まとめ

`MailDetailScreen.kt` は、ユーザーが選択したメールの内容をじっくり読むための画面です。`MailDetailViewModel` と連携し、指定されたメールの情報を取得して表示します。現在はシンプルなテキスト表示ですが、将来的にはHTMLメールの表示対応や、添付ファイルの扱いなど、よりリッチな機能拡張が考えられます。
