# Data Execution Prevention(DEP)
- データ領域にあるデータがプログラムとして実行されるのを防止する機能

## ハードウェアDEP
- メモリに記録されたデータがプログラムとして実行されるのを防止する機能
- バッファオーバーフロー攻撃を防止できる

## ソフトウェアDEP(Safe Structured Exception Handling, SafeSEH)
- プログラムの実行時に例外を処理するコードであるハンドラーがデータ領域にあることを検知して、そのプログラムを異常終了させる機能
- SEH Overwriteを防止できる