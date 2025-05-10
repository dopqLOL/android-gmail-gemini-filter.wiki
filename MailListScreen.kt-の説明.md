# MailListScreen.kt の説明 5/10更新

`MailListScreen.kt` ファイルは、ユーザーが受信したメールの一覧を表示するための画面を定義しています。Gmailの受信トレイのように、複数のメールがリスト形式で表示され、ユーザーはここから読みたいメールを選択できます。

## ファイルの役割

このファイルの主な役割は以下の通りです。

1.  **メール一覧の表示**: `MailListViewModel` から取得したメールのリストを、スクロール可能な形式で画面に表示します。
2.  **各メールアイテムの表示**: 一覧の中の各メールについて、差出人、件名、受信日時、重要度インジケータなどの情報を分かりやすく表示します。
3.  **ユーザー操作の受付**: ユーザーがリスト内の特定のメールアイテムをタップする操作を受け付けます。
4.  **メール詳細画面への遷移**: メールアイテムがタップされたら、そのメールの詳細情報を表示する画面 (`MailDetailScreen`) へ移動するように `NavController` に指示を出します。
5.  **ViewModelとの連携**: `MailListViewModel` という、この画面専用のロジックやデータを担当する部品と連携します。ViewModelからメールのリストを取得したり、メールアイテムがクリックされたことをViewModelに通知したりします。

## 主要なコードの説明

```kotlin
package com.github.dopqlol.androidgmailgeminifilter.ui.screens

import androidx.compose.foundation.background // 背景色を設定するため
import androidx.compose.foundation.clickable // クリック可能にするため
import androidx.compose.foundation.layout.* // UI部品の配置やサイズ調整に使う
import androidx.compose.foundation.lazy.LazyColumn // スクロール可能なリスト表示部品
import androidx.compose.foundation.lazy.items // LazyColumnでリストの各要素を処理する部品
import androidx.compose.material3.Card // カード型のUI部品
import androidx.compose.material3.CardDefaults // Cardのデフォルト設定
import androidx.compose.material3.MaterialTheme // アプリのテーマ情報
import androidx.compose.material3.Text // 文字表示部品
import androidx.compose.runtime.Composable // Jetpack Composeの特別な関数であることを示す
import androidx.compose.ui.Alignment // UI部品の配置位置を指定する
import androidx.compose.ui.Modifier // 見た目や動作を調整する
import androidx.compose.ui.tooling.preview.Preview // Android Studioでプレビュー表示するため
import androidx.compose.ui.unit.dp // サイズの単位
import androidx.navigation.NavController // 画面遷移を制御する「案内人」
import androidx.navigation.compose.rememberNavController // NavControllerを記憶・再利用する部品
import com.github.dopqlol.androidgmailgeminifilter.ui.model.MailItem // メールアイテムのデータ構造
import com.github.dopqlol.androidgmailgeminifilter.navigation.Screen // 画面ルート定義
import com.github.dopqlol.androidgmailgeminifilter.ui.theme.AppTheme // アプリのテーマ
import androidx.compose.runtime.collectAsState // StateFlowの値を監視するため
import androidx.compose.runtime.getValue // StateFlowの値を取り出すため
import androidx.hilt.navigation.compose.hiltViewModel // Hiltを使ってViewModelを取得する部品
import com.github.dopqlol.androidgmailgeminifilter.ui.viewmodels.MailListViewModel // この画面専用のViewModel

@Composable
fun MailListScreen(
    navController: NavController, // 画面遷移の「案内人」
    viewModel: MailListViewModel = hiltViewModel() // MailListViewModelのインスタンスを取得
) {
    // viewModel.mailItems (StateFlow) の値を監視し、変更があれば画面を再描画する
    val mailItems by viewModel.mailItems.collectAsState()

    // LazyColumnは、画面に表示されている部分だけを描画する効率的なリスト表示部品
    LazyColumn(
        modifier = Modifier.fillMaxSize() // 画面いっぱいに広げる
    ) {
        // items(リストデータ) { 各アイテムの描画処理 }
        items(mailItems) { mailItem -> // mailItemsリストの各mailItemに対して処理を行う
            MailItemRow( // 各メールの行を表示する専用のComposable関数を呼び出す
                mailItem = mailItem,
                onItemClick = { mailId -> // メールアイテムがクリックされたときの処理
                    viewModel.onMailItemClicked(mailId) // ViewModelにクリックイベントを通知
                    // Screen.MailDetail.createRoute(mailId) で詳細画面へのルート文字列を生成し、遷移
                    navController.navigate(Screen.MailDetail.createRoute(mailId))
                }
            )
        }
    }
}

@Composable
fun MailItemRow(mailItem: MailItem, onItemClick: (String) -> Unit) {
    // Cardは情報をカード形式で表示するための部品
    Card(
        modifier = Modifier
            .fillMaxWidth() // 横幅いっぱいに広げる
            .padding(horizontal = 8.dp, vertical = 4.dp) // 周囲に余白を設定
            .clickable { onItemClick(mailItem.id) }, // カード全体をクリック可能にし、クリック時にonItemClickを呼び出す
        colors = CardDefaults.cardColors(
            containerColor = MaterialTheme.colorScheme.surfaceVariant // カードの背景色をテーマから設定
        )
    ) {
        // Rowは、中の部品を横に並べるためのコンテナ
        Row(
            modifier = Modifier
                .fillMaxWidth() // 横幅いっぱいに広げる
                .padding(16.dp), // カードの内側に余白を設定
            verticalAlignment = Alignment.CenterVertically // 中の部品を垂直方向の中央に揃える
        ) {
            // 重要度を示す丸いインジケータのプレースホルダー (仮の表示)
            Box(
                modifier = Modifier
                    .size(12.dp) // サイズを12dp四方に設定
                    // TODO: 将来的にはmailItem.importanceに応じて色を変える
                    .background(MaterialTheme.colorScheme.primary) // 仮にテーマのプライマリカラーを設定
            )

            Spacer(modifier = Modifier.width(16.dp)) // インジケータとテキストの間に16dpの隙間を作る

            // Columnは、中の部品を縦に並べるためのコンテナ (差出人、件名、日付を縦に並べる)
            Column(modifier = Modifier.weight(1f)) { // 残りの横幅をすべて使うように設定
                Text(
                    text = mailItem.sender, // 差出人を表示
                    style = MaterialTheme.typography.titleMedium, // テキストスタイルをテーマから設定
                    color = MaterialTheme.colorScheme.onSurfaceVariant // 文字色をテーマから設定
                )
                Text(
                    text = mailItem.subject, // 件名を表示
                    style = MaterialTheme.typography.bodyMedium,
                    color = MaterialTheme.colorScheme.onSurfaceVariant
                )
                Text(
                    text = mailItem.date, // 受信日時を表示
                    style = MaterialTheme.typography.bodySmall,
                    color = MaterialTheme.colorScheme.onSurfaceVariant
                )
            }
        }
    }
}

// プレビュー用のコード
@Preview(showBackground = true)
@Composable
fun MailListScreenPreview() {
    AppTheme {
        // プレビュー用にダミーのNavControllerとViewModelを渡す
        // 実際のアプリではHiltがViewModelを注入する
        val navController = rememberNavController()
        // MailListViewModelのプレビュー用インスタンスを直接作るか、
        // Hiltを使わない形でプレビュー用のダミーデータを持つViewModelを用意する必要がある。
        // ここでは簡単のため、hiltViewModel()のデフォルト動作に任せるが、
        // プレビューでデータ表示を確認したい場合は、ダミーデータを持つViewModelを明示的に渡す。
        MailListScreen(navController = navController)
    }
}
```

### `@Composable fun MailListScreen`

* **役割**: メール一覧画面全体のUIを構築し、ユーザー操作に応じてViewModelと連携するJetpack Compose関数です。
* **引数**:
    * `navController: NavController`: 画面遷移を制御するための「案内人」。
    * `viewModel: MailListViewModel = hiltViewModel()`: この画面のデータとロジックを管理する `MailListViewModel`。Hiltによって自動的にインスタンスが提供されます。
* **中の処理**:
    1.  `val mailItems by viewModel.mailItems.collectAsState()`: `MailListViewModel` が公開している `mailItems` という `StateFlow`（状態の流れを監視できる特別な入れ物）を監視します。`mailItems` の中身（メールのリスト）が変わると、この `MailListScreen` が自動的に再描画され、画面が最新の状態に更新されます。`by` キーワードと `collectAsState()` を使うことで、`mailItems` を通常のリストのように扱えます。
    2.  `LazyColumn(...) { ... }`: スクロール可能なリストを表示します。`LazyColumn` は、画面に見えている範囲のアイテムだけを描画するため、大量のデータを効率的に表示できます。
        * `modifier = Modifier.fillMaxSize()`: `LazyColumn` を画面いっぱいに広げます。
    3.  `items(mailItems) { mailItem -> ... }`: `mailItems` リストの中の各 `mailItem`（個々のメール情報）に対して、ブロック内の処理を繰り返します。
        * `MailItemRow(...)`: 各メールアイテムの表示を担当する別のComposable関数 `MailItemRow` を呼び出します。
            * `mailItem = mailItem`: 現在処理しているメールアイテムの情報を渡します。
            * `onItemClick = { mailId -> ... }`: `MailItemRow` がクリックされたときに実行される処理を定義して渡します。
                * `viewModel.onMailItemClicked(mailId)`: ViewModelに、どのメールIDのアイテムがクリックされたかを伝えます。
                * `navController.navigate(Screen.MailDetail.createRoute(mailId))`: `NavController` を使って、メール詳細画面 (`MailDetailScreen`) へ遷移します。`Screen.MailDetail.createRoute(mailId)` は、選択されたメールのIDを使って、詳細画面への正しいルート文字列（例: `"mailDetail/123"`）を生成します。

### `@Composable fun MailItemRow`

* **役割**: メール一覧の中の1行（1つのメールアイテム）の見た目を定義するJetpack Compose関数です。
* **引数**:
    * `mailItem: MailItem`: 表示するメールのデータ（`MailItem`型）。`id`, `sender`, `subject`, `date`, `importance` といった情報を持っています。
    * `onItemClick: (String) -> Unit`: このメールアイテムがクリックされたときに呼び出される関数です。クリックされたメールのID（文字列）を引数として受け取ります。
* **中の処理**:
    1.  `Card(...) { ... }`: メールアイテム全体をカード風の見た目で囲みます。
        * `modifier = Modifier.fillMaxWidth().padding(...).clickable { onItemClick(mailItem.id) }`: カードを横幅いっぱいにし、周囲に余白を設け、クリック可能にします。クリックされたら、引数で受け取った `onItemClick` 関数を、このメールのID (`mailItem.id`) を渡して呼び出します。
        * `colors = CardDefaults.cardColors(containerColor = MaterialTheme.colorScheme.surfaceVariant)`: カードの背景色を、アプリのテーマで定義された `surfaceVariant` 色に設定します。
    2.  `Row(...) { ... }`: カードの中の要素（インジケータ、テキスト情報）を横方向に並べます。
        * `verticalAlignment = Alignment.CenterVertically`: 横に並べた要素を、垂直方向（上下）の中央に揃えます。
    3.  `Box(...)`: 重要度を示すための丸いインジケータ（色付きの小さな四角や円）を表示する場所です。
        * `modifier = Modifier.size(12.dp).background(MaterialTheme.colorScheme.primary)`: サイズを12dpにし、背景色をテーマのプライマリカラーに設定しています（これは仮の表示で、将来的にはメールの重要度に応じて色が変わる予定です）。
    4.  `Spacer(modifier = Modifier.width(16.dp))`: インジケータとテキストの間に16dpのスペースを空けます。
    5.  `Column(modifier = Modifier.weight(1f)) { ... }`: 残りの利用可能な横幅すべてを使って、差出人、件名、受信日時を縦に並べます。
        * `Text(text = mailItem.sender, ...)`: 差出人のテキストを表示します。
        * `Text(text = mailItem.subject, ...)`: 件名のテキストを表示します。
        * `Text(text = mailItem.date, ...)`: 受信日時のテキストを表示します。
        * 各 `Text` には、`style`（文字の大きさや太さなど）と `color`（文字色）がアプリのテーマから設定されています。

## まとめ

`MailListScreen.kt` は、`MailListViewModel` から提供されるメールデータを元に、ユーザーが操作しやすい形でメールの一覧を表示します。各メールアイテムは `MailItemRow` によって描画され、タップすることで対応するメールの詳細画面へ遷移する機能を提供します。`LazyColumn` の使用により、多数のメールも効率的に表示できるようになっています。
