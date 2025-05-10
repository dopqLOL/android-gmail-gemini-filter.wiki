# MailListViewModel.kt の説明 5/10更新

`MailListViewModel.kt` ファイルは、メール一覧画面 (`MailListScreen.kt`) の「頭脳」として機能し、画面に表示するメールのリストを管理したり、ユーザーの操作に応じた処理を行ったりします。

## ファイルの役割

ViewModelは、UI（画面の見た目）とビジネスロジック（アプリが行うべき処理やデータの扱い）を分けることで、アプリの構造をきれいに保ち、テストや改修をしやすくする役割があります。`MailListViewModel` の主な役割は以下の通りです。

1.  **メールリストの取得と管理**: `MailRepository`（メールデータを実際に取ってくる部品）を通じて、表示すべきメールのリストを取得し、それをUIが利用できる形で保持・提供します。
2.  **UIへのデータ提供**: 取得したメールのリストを `StateFlow` という仕組みを使って `MailListScreen` に公開します。`StateFlow` を使うと、データが更新されたときにUIが自動的に再描画されるようになります。
3.  **ユーザー操作への応答**: メール一覧画面でのユーザー操作（例: 特定のメールアイテムがクリックされた）を受け取り、それに応じた処理（例: 詳細画面への遷移準備、ログ出力など）を行います。
4.  **ライフサイクル対応**: 画面が回転したりしても、ViewModel内のデータ（メールリストなど）は保持されるため、ユーザー体験が向上します。

## 主要なコードの説明

```kotlin
package com.github.dopqlol.androidgmailgeminifilter.ui.viewmodels

import androidx.lifecycle.ViewModel // ViewModelの基本クラス
import androidx.lifecycle.viewModelScope // ViewModel内で非同期処理を安全に行うための部品
import com.github.dopqlol.androidgmailgeminifilter.ui.model.MailItem // メールアイテムのデータ構造
import dagger.hilt.android.lifecycle.HiltViewModel // HiltでViewModelをDIするためのアノテーション
import kotlinx.coroutines.flow.MutableStateFlow // 書き換え可能なStateFlow (ViewModel内部で使用)
import kotlinx.coroutines.flow.StateFlow // 読み取り専用のStateFlow (UIに公開)
import kotlinx.coroutines.flow.asStateFlow // MutableStateFlowをStateFlowに変換
import kotlinx.coroutines.launch // コルーチン（非同期処理）を開始する
import javax.inject.Inject // Hiltで依存性を注入するために使うアノテーション
import com.github.dopqlol.androidgmailgeminifilter.data.repository.MailRepository // メールデータを取得するためのリポジトリ

@HiltViewModel // このクラスがHiltによって管理されるViewModelであることを示す
class MailListViewModel @Inject constructor(
    private val mailRepository: MailRepository // MailRepositoryのインスタンスをHiltから注入
) : ViewModel() {

    // UIに公開するメールアイテムのリスト (読み取り専用のStateFlow)
    // _mailItemsはViewModel内部でのみ変更可能 (MutableStateFlow)
    private val _mailItems = MutableStateFlow<List<MailItem>>(emptyList())
    // mailItemsはUI側から参照するための読み取り専用のStateFlow
    // .asStateFlow()でMutableStateFlowをStateFlowに変換して公開する
    val mailItems: StateFlow<List<MailItem>> = _mailItems.asStateFlow()

    // ViewModelが作成されたときに一度だけ実行される初期化ブロック
    init {
        loadMailItems() // メールアイテムの読み込み処理を開始
    }

    // メールアイテムをリポジトリから非同期で読み込む関数
    private fun loadMailItems() {
        // viewModelScope.launchを使って、ViewModelのライフサイクルに連動したコルーチンを開始
        // これにより、ViewModelが破棄されるときにコルーチンも自動的にキャンセルされる
        viewModelScope.launch {
            // mailRepositoryからメールのリストを取得し (suspend関数なのでコルーチン内で呼び出す)
            // _mailItemsの値を更新する。これにより、mailItemsを監視しているUIが再描画される。
            _mailItems.value = mailRepository.getMails()
        }
    }

    // メールアイテムがクリックされたときに呼び出される関数
    fun onMailItemClicked(mailId: String) {
        // TODO: 必要であれば、クリックされたメールに関する追加処理をここに記述
        // 例えば、既読状態にするAPIを呼び出す、など。

        // 現在はデバッグ用にコンソールにメッセージを出力するだけ
        println("Mail item clicked in ViewModel: $mailId")
    }
}
```

### クラス: `MailListViewModel`

* **役割**: メール一覧画面 (`MailListScreen`) の表示データとユーザー操作に対するロジックを担当します。
* **継承**: `androidx.lifecycle.ViewModel`
* **アノテーション**: `@HiltViewModel`
* **コンストラクタ**:
    * `@Inject constructor(private val mailRepository: MailRepository)`: Hiltに対して、このViewModelを生成する際に `MailRepository` のインスタンスが必要であることを伝えています。Hiltは `@Module` で定義された方法（この場合は `AppModule.kt` の `bindMailRepository`）に従って `MailRepository` の実装（現在は `MockMailRepositoryImpl`）を用意し、このコンストラクタに渡してくれます。`private val` で宣言することで、このViewModelクラス内で `mailRepository` をプロパティとして使えるようになります。

### プロパティ: `_mailItems` と `mailItems`

* `private val _mailItems = MutableStateFlow<List<MailItem>>(emptyList())`:
    * **役割**: メールアイテムのリスト (`List<MailItem>`) を保持するための入れ物です。`MutableStateFlow` は「書き換え可能な `StateFlow`」で、ViewModel内部でリストの内容を更新するために使います。
    * 初期値として `emptyList()` (空のリスト) を設定しています。
    * `private` になっているため、このViewModelクラスの外部から直接 `_mailItems` の値を変更することはできません。これは、データの変更を一箇所（ViewModel内）に集約し、管理しやすくするためです。
* `val mailItems: StateFlow<List<MailItem>> = _mailItems.asStateFlow()`:
    * **役割**: `_mailItems` の内容を、UI側 (`MailListScreen`) に読み取り専用の形で公開するためのプロパティです。`StateFlow` は、現在の状態とその後の状態変化を監視できる仕組みです。
    * `_mailItems.asStateFlow()` によって、書き換え可能な `_mailItems` を読み取り専用の `StateFlow` に変換しています。
    * `MailListScreen` はこの `mailItems` を監視し、その値が変化すると自動的に画面を再描画します。

### `init` ブロック

* **役割**: `MailListViewModel` のインスタンスが生成された直後に一度だけ実行される処理を書く場所です。
* `loadMailItems()`: このViewModelが作られたらすぐに `loadMailItems` 関数を呼び出して、メールのリストを読み込み始めます。

### 関数: `loadMailItems`

* **役割**: `mailRepository` を使ってメールのリストを非同期で取得し、`_mailItems` の値を更新するプライベート関数です。
* `viewModelScope.launch { ... }`: `viewModelScope` はViewModel専用のコルーチンスコープです。このスコープ内で `launch` を使ってコルーチン（非同期処理の単位）を開始すると、ViewModelが破棄されるタイミングで自動的にコルーチンもキャンセルされるため、メモリリークなどを防ぐことができます。
* `_mailItems.value = mailRepository.getMails()`:
    * `mailRepository.getMails()`: `MailRepository` の `getMails` 関数を呼び出します。この関数は `suspend` キーワードが付いているため、コルーチン内で呼び出す必要があります。メールデータの取得には時間がかかる可能性があるため、非同期で処理されます。
    * 取得したメールのリストを `_mailItems.value` に代入することで、`StateFlow` の値が更新され、これを監視している `MailListScreen` が新しいメールリストで再描画されます。

### 関数: `onMailItemClicked`

* **役割**: `MailListScreen` でユーザーが特定のメールアイテムをクリックしたときに呼び出される関数です。
* **引数**:
    * `mailId: String`: クリックされたメールアイテムのID。
* **戻り値**: なし (`Unit`)。
* **中の処理**:
    * `// TODO: ...`: 将来的に、メールがクリックされた際の追加処理（例: 既読にする、分析データを送信するなど）を記述する場所です。
    * `println(...)`: 現在は、どのメールがクリックされたかをコンソールに表示するデバッグ用のメッセージです。

## ViewModelとUI (MailListScreen) の連携

1.  `MailListScreen` で `val viewModel: MailListViewModel = hiltViewModel()` によりViewModelのインスタンスが取得されます。
2.  ViewModelの `init` ブロックで `loadMailItems()` が呼ばれ、非同期でメールリストの取得が開始されます。
3.  `mailRepository.getMails()` が完了すると、`_mailItems.value` が更新されます。
4.  `MailListScreen` では `val mailItems by viewModel.mailItems.collectAsState()` によって `mailItems` の変化を監視しているため、新しいメールリストで画面が自動的に再描画されます。
5.  ユーザーがメール一覧のアイテムをタップすると、`MailListScreen` から `viewModel.onMailItemClicked(mailId)` が呼び出され、ViewModel側で対応する処理が行われます。

## まとめ

`MailListViewModel.kt` は、メール一覧画面の表示に必要なデータを準備・管理し、ユーザーの操作に応じたビジネスロジックを実行する責任を持ちます。`MailRepository` からデータを取得し、それを `StateFlow` を介してUIに提供することで、リアクティブ（データの変更に反応してUIが自動更新される）なUIを実現しています。
