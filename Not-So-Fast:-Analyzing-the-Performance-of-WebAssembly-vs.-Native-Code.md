# IEEE Citation
```tex
@inproceedings{Jangda2019WasmPerformance,
author = {A. Jangda and others},
title = {Not So Fast: Analyzing the Performance of {WebAssembly} vs. Native Code},
booktitle = {2019 USENIX Annual Technical Conference (USENIX ATC 19)},
year = {2019},
isbn = {978-1-939133-03-8},
address = {Renton, WA},
pages = {107--120},
url = {https://www.usenix.org/conference/atc19/presentation/jangda},
publisher = {USENIX Association},
month = jul,
}
```

# 概要
- WebAssemnlyはC、C++のような言語で書かれたコードのコンパイルターゲットとして動作することを目的とした低レベルのバイトコード
- ネイティブコードと、WebAssemblyのコードの性能を比較した際の差を調査
- Unix　APIを利用したアプリケーションでベンチマークテストを実行
  - WebAssemblyの実行速度: ネイティブコードと比べて、Firefoxでは平均45%、Chromeでは平均55%遅い
  - WebAssemblyコンパイラーによる最適化の不足や、コード生成に問題がある可能性もあるし、WebAssemblyに固有の、すなわち標準に従った結果そのようになった可能性もある
- JavaScriptは効率的にコンパイルすることが難しい
  - 一般的に、JavaScriptで書かれたアプリケーションや、JavaScriptにトランスパイルされたアプリケーションの実行速度は、ネイティブコードで書かれたアプリケーションよりも遥かに遅い
- WebAssemblyはガベージコレクションを必要としない低レベルの静的型付け言語
  - JavaScriptとの相互運用性をサポート
- WebAssemblyの目標: Webブラウザで実行できる、ユニバーサルコンパイラターゲットとして機能させること
  - これを実現するために、WebAssemblyはコンパイルと実行が高速で、Webブラウザとアーキテクチャ間で移植性があり、型とメモリのあん税制を保証するように設計されている
- 現在WebAssemblyは主要なWebブラウザでサポートされている
- いくつかのプログラミング言語では、WebAssemblyが急速に採用されており、C, C++, C#,Go, Rustのバックエンドがある。
- WebAssemblyにコンパイルされると、最新のデバイスであるかどうかを問わず、ブラウザのサンドボックスで安全に実行できる
- 先行研究のデータをまとめると、ネイティブコードと比べたときのWebAssemblyのパフォーマンスは、継続的に改善されているように見える
  - これまでの研究で行われていたWebAssemblのベンチマークは、WebAssemblyが目的とするユースケースを代表しているのか？
- 先行研究で使用されているPolybenchCというベンチマークスイートは、コンパイラにおける多面体ループ最適化の効果を測定するために設計されている
  - このスイートに含まれるベンチマークはいずれも、完全なアプリケーションではなく、小さな科学計算カーネルである
- WebAssemblyはWeb上の科学カーネルを高速化するように設計されているが、さらに、よりリッチなフルアプリケーションに対しても設計されている。
  - WebAssemblyのドキュメントで示されているユースケースとしては、科学カーネル、画像編集、ビデオ編集、　画像認識、科学的可視化、シミュレーション、プログラミング言語のインタープリター、仮想マシン、POSIXアプリケーションなどがある
    - https://webassembly.org/docs/use-cases/
  - すなわち、PolybenchCの科学カーネルにおけるWebAssemblyの性能は、異なる種類のアプリケーションでWebAssemblyが良好な性能を発揮することを意味するものではない。
- BROWSIXは、ブラウザ上でフル機能のUnixアプリケーションを実行できるフレームワーク
  - JavaScriptを使用して、Unix互換のカーネルを実装している
  - プロセス、ファイル、パイプ、ブロッキングI/O、その他のUnix機能を完全にサポート
- BROWSIX-WASMを開発
  - UnixプログラムをWebAssemblyにコンパイルしてWebブラウザで実行できるようにするもの
- BROWSIX-SPECを開発
  - BROWSIX-WASMを拡張
  - アプリケーション性能を細かく測定するためのもの
- WebAssemblyによって生成された命令は、ネイティブコードよりもロード命令とストア命令が多いため、ネイティブコードよりもパフォーマンスが低い
  - Chrome: ロードが2.02倍、ストアが2.30倍
  - Firefox: ロードが1.92倍、ストアが2.16倍
  - レジスタの利用可能性が低下したこと、レジスタアロケータの最適化不足、x86アドレッシングモードを効果的に利用できなかったことが原因
    - WebAssemblyは、いくつかの動的な安全性のチェックが必要
      - WebAssemblyによって生成される命令はより多くの分岐を持つ
    - WebAssemblyはより多くの命令を生成するため、L1命令のキャッシュミスが多くなる
