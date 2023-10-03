# Stack Smashing Protection(SSP)
- スタック上にcanaryという値を配置し、関数の実行前と実行後にその値を参照して比較することで、canaryの値が変更されているかどうかを確認する
- スタックバッファオーバーフローを防止できる