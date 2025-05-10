# MailDetailViewModel.kt の説明 5/10更新

`MailDetailViewModel.kt` ファイルは、メール詳細画面 (`MailDetailScreen.kt`) の「頭脳」として機能し、特定のメールの詳細情報を管理・提供する役割を担います。

## ファイルの役割

`MailDetailViewModel` の主な役割は以下の通りです。

1.  **特定メールの詳細情報取得と管理**: メール一覧画面から渡された「メールID」に基づき、`MailRepository` を通じて該当するメールの詳細情報を取得し、それをUIが利用できる形で保持・提供します。
2.  **UIへのデータ提供**: 取得したメール詳細情報を `StateFlow` を使って `MailDetailScreen` に公開します。データが更新された際にUIが自動的に再描画されるようにします。
3.  **ナビゲーション引数の処理**: `SavedStateHandle` を利用して、画面遷移時に渡されたメールIDを安全に受け取ります。
4.  **ライフサイクル対応**: ViewModelの特性として、画面回転などがあってもデータを保持し続けます。

## 主要なコードの説明

```kotlin
package com.github.dopqlol.androidgmailgeminifilter.ui.viewmodels

import androidx.lifecycle.SavedStateHandle // ナビゲーション引数や画面の状態を安全に扱うための部品
import androidx.lifecycle.ViewModel // ViewModelの基本クラス
import androidx.lifecycle.viewModelScope // ViewModel内で非同期処理を安全に行うための部品
import com.github.dopqlol.androidgmailgeminifilter.ui.model.MailDetail // メール詳細のデータ構造
import dagger.hilt.android.lifecycle.HiltViewModel // HiltでViewModelをDIするためのアノテーション
import kotlinx.coroutines.flow.MutableStateFlow // 書き換え可能なStateFlow
import kotlinx.coroutines.flow.StateFlow // 読み取り専用のStateFlow
import kotlinx.coroutines.flow.asStateFlow // MutableStateFlowをStateFlowに変換
import kotlinx.coroutines.launch // コルーチンを開始する
import javax.inject.Inject // Hiltで依存性を注入するために使うアノテーション
import com.github.dopqlol.androidgmailgeminifilter.data.repository.MailRepository // メールデータを取得するためのリポジトリ

@HiltViewModel // このクラスがHiltによって管理されるViewModelであることを示す
class MailDetailViewModel @Inject constructor(
    private val savedStateHandle: SavedStateHandle, // ナビゲーション引数等を受け取るためのハンドル
    private val mailRepository: MailRepository // MailRepositoryのインスタンスをHiltから注入
) : ViewModel() {

    // UIに公開するメール詳細の状態 (読み取り専用のStateFlow)
    // MailDetail? は、MailDetailオブジェクトまたはnull（データがない場合）を表す
    private val _mailDetail = MutableStateFlow<MailDetail?>(null)
    val mailDetail: StateFlow<MailDetail?> = _mailDetail.asStateFlow()

    // ナビゲーション引数からメールIDを取得するキー (AppNavigation.ktで定義したものと一致させる)
    private val mailIdArgumentKey = "mailId"
    // savedStateHandleから、指定されたキーでメールIDを取得する
    private val mailId: String? = savedStateHandle.get<String>(mailIdArgumentKey)

    // ViewModelが作成されたときに一度だけ実行される初期化ブロック
    init {
        loadMailDetail() // メール詳細の読み込み処理を開始
    }

    // メール詳細をリポジトリから非同期で読み込む関数
    private fun loadMailDetail() {
        viewModelScope.launch { // ViewModelのライフサイクルに連動したコルーチンを開始
            if (mailId != null) { // メールIDが取得できている場合のみ処理を実行
                println("MailDetailViewModel: Received mailId = $mailId") // デバッグ用ログ
                // mailRepositoryから指定されたIDのメール詳細を取得し、_mailDetailの値を更新
                _mailDetail.value = mailRepository.getMailDetail(mailId)
            } else {
                println("MailDetailViewModel: mailId is null. Cannot load mail detail.") // デバッグ用ログ
                _mailDetail.value = null // メールIDがない場合はnullを設定
            }
        }
    }
}
```

### クラス: `MailDetailViewModel`

* **役割**: メール詳細画面 (`MailDetailScreen`) に表示する特定のメールの詳細データと、それに関連するロジックを担当します。
* **継承**: `androidx.lifecycle.ViewModel`
* **アノテーション**: `@HiltViewModel`
* **コンストラクタ**:
    * `@Inject constructor(private val savedStateHandle: SavedStateHandle, private val mailRepository: MailRepository)`:
        * `savedStateHandle: SavedStateHandle`: Hiltから自動的に注入される特別なオブジェクトです。これを使うと、画面遷移時に渡された引数（この場合はメールID）や、プロセスが再作成された場合でも保持しておきたい少量のデータを安全に扱うことができます。
        * `mailRepository: MailRepository`: メールデータを取得するためのリポジトリ。Hiltによってインスタンスが注入されます。

### プロパティ: `_mailDetail` と `mailDetail`

* `private val _mailDetail = MutableStateFlow<MailDetail?>(null)`:
    * **役割**: 特定のメールの詳細情報 (`MailDetail` オブジェクト) を保持します。`MailDetail?` となっているのは、データがまだ読み込まれていない場合や、該当するメールが見つからなかった場合に `null` になる可能性があるためです。
    * 初期値は `null` です。
* `val mailDetail: StateFlow<MailDetail?> = _mailDetail.asStateFlow()`:
    * **役割**: `_mailDetail` の内容をUI側 (`MailDetailScreen`) に読み取り専用で公開します。UIはこの `mailDetail` を監視し、値が変わると画面を更新します。

### プロパティ: `mailIdArgumentKey` と `mailId`

* `private val mailIdArgumentKey = "mailId"`:
    * **役割**: `AppNavigation.kt` でメール詳細画面への遷移時に引数として渡されるメールIDの「キー名」を定義しています。このキー名を使って `savedStateHandle` から値を取り出します。
* `private val mailId: String? = savedStateHandle.get<String>(mailIdArgumentKey)`:
    * **役割**: `savedStateHandle` を使って、ナビゲーション引数として渡されたメールIDを取得します。`.get<String>(key)` で、指定したキーに対応する文字列型の値を取り出します。もし値が存在しない場合は `null` が返ります。

### `init` ブロック

* `loadMailDetail()`: ViewModelが生成された直後に、メール詳細情報を読み込む処理を開始します。

### 関数: `loadMailDetail`

* **役割**: `mailId` が `null` でなければ、そのIDを使って `mailRepository` からメールの詳細情報を非同期で取得し、`_mailDetail` を更新します。
* `viewModelScope.launch { ... }`: ViewModelのライフサイクルに合わせたコルーチン内で非同期処理を実行します。
* `if (mailId != null) { ... }`: `mailId` が正常に取得できている（`null` ではない）ことを確認してから処理を進めます。これは、`mailId` がなければどのメールの詳細を取得すればよいか分からないためです。
* `_mailDetail.value = mailRepository.getMailDetail(mailId)`: `mailRepository` の `getMailDetail` 関数を、取得した `mailId` を引数にして呼び出します。この関数は `suspend` 関数であるため、コルーチン内で実行されます。取得結果（`MailDetail` オブジェクトまたは `null`）で `_mailDetail` の値を更新します。
* `else { _mailDetail.value = null }`: もし `mailId` が `null` だった場合は、`_mailDetail` も `null` に設定し、データがない状態を示します。

## ViewModelとUI (MailDetailScreen) の連携

1.  メール一覧画面でユーザーが特定のメールをタップすると、`AppNavigation.kt` の定義に従ってメールIDが引数としてメール詳細画面に渡されます。
2.  メール詳細画面 (`MailDetailScreen`) が表示される際、Hiltが `MailDetailViewModel` のインスタンスを生成します。このとき、`SavedStateHandle` にはナビゲーション引数として渡されたメールIDが含まれています。
3.  ViewModelの `init` ブロックで `loadMailDetail()` が呼び出されます。
4.  `loadMailDetail()` 内で、`savedStateHandle` からメールIDが取得され、そのIDを使って `mailRepository.getMailDetail()` が非同期で実行されます。
5.  取得結果で `_mailDetail.value` が更新されると、`MailDetailScreen` で `viewModel.mailDetail.collectAsState()` によって監視されているため、画面が自動的に再描画され、メールの詳細情報が表示されます。メールIDが無効だったり、データの取得に失敗したりした場合は、`mailDetail` が `null` のままなので、`MailDetailScreen` の `else` ブロック（例: 「Loading...」やエラーメッセージ）が表示されます。

## まとめ

`MailDetailViewModel.kt` は、特定のメールの詳細情報を画面に表示するためのデータ準備と管理を行います。`SavedStateHandle` を使って安全にメールIDを受け取り、`MailRepository` を介してデータを取得し、`StateFlow` を通じてUIにそのデータを提供することで、関心の分離とリアクティブなUI更新を実現しています。
