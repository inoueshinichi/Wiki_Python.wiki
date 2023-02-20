### 参考
+ https://blog.imind.jp/entry/2019/05/06/195824

### 組み込みException
| クラス名 | Hard/Soft 由来 | 用途 |
| :-- | :-- | :-- |
| BaseException | - | すべてのExceptionの基底クラス |
| Exception | - | すべてのnon-exitなExceptionの基底クラス |
| ArithmeticError | **Hard **| OverflowErrorやZeroDivisionErrorの基底クラス |
| FloatingPointError | **Hard **| 浮動小数点数例外 |
| OverflowError | **Hard **| バッファオーバーフロー例外 |
| ZeroDivisionError | **Hard **| ゼロ除算例外 |
| AssertionError | Soft | assert失敗時例外 |
| AttributeError | Soft | attributeの参照や代入に失敗時例外 |
| BufferError | Soft | Buffer操作失敗時例外 |
| EOFError | Soft | 不正なEOF検出時例外 |
| ImportError | Soft | ModuleNotFoundErrorの親クラス |
| ModuleNotFoundError | Soft | importモジュールが見つからない |
| LookupError | Soft | IndexError, KeyErrorの親クラス |
| IndexError | Soft | 範囲外のindexを参照 |
| KeyError | Soft | 存在しない辞書のキーを参照 |
| MemoryError | **Hard **| メモリ不足例外 |
| NameError | Soft | 存在しない名前（ローカル変数等）を参照 |
| UnboundLocalError | Soft | 代入されていない変数を参照(ダングリングポインタの参照) |
| OSError | Soft | システム関数エラー |
| BlockingIOError | Soft | ノンブロッキング操作をブロック |
| ChildProcessError | Soft | 子プロセス操作エラー |
| ConnectionError | Soft | コネクションエラー (プロセス間通信エラー?)の基底クラス |
| BrokenPipeError | Soft | 壊れたパイプを操作した際のエラー |
| ConnectionAbortedError | Soft | Abortしたコネクションを操作した時のエラー |
| ConnectionRefusedError | Soft | ゴミデータが入っているコネクションを操作したと時のエラー |
| ConnectionResetError | Soft | リセットされたコネクションを操作した時のエラー |
| FileExistsError | Soft | ファイルが既にある |
| FileNotFoundError | Soft | ファイルがない |
| InterruptedError | Soft | 中断エラー |
| IsADirectoryError | Soft | ディレクトリを操作 |
| NotADirectoryError | Soft | ディレクトリではない |
| PermissionError | Soft | 権限エラー |
| ProcessLookupError | Soft | 存在しないプロセスを参照 |
| TimeoutError | Soft | タイムアウト |
| ReferenceError | Soft | 弱参照で回収済みの参照にアクセス |
| RuntimeError | Soft | 他に分類できない実行エラー |
| NotImplementedError | Soft | 未実装エラー |
| RecursionError | Soft | 再帰回数上限超え |
| StopAsyncIteration | Soft | イテレーション停止（anextで使う）|
| StopIteration | Soft | イテレーション停止（nextで使う）|
| SyntaxError | Soft | 構文エラー |
| IndentationError | Soft | インデントエラー |
| TabError | Soft | インデントでタブとスペースが一貫しない |
| SystemError | Soft | システムエラー |
| TypeError | Soft | 型がおかしい |
| ValueError | Soft | 値がおかしい |
| UnicodeError | Soft | Unicodeエラーの基底クラス |
| UnicodeDecodeError | Soft | Unicodeのdecodeでのエラー |
| UnicodeEncodeError | Soft | Unicodeのencodeでのエラー |
| UnicodeTranslateError | Soft | Unicodeの変換エラー |
| GeneratorExit | Soft | 閉じたgeneratorへの操作 |
| KeyboardInterrupt | Soft | Ctrl+c等のキーボードでの停止 |
| SystemExit | Soft | sys.exit()でのプログラムの停止 | 


