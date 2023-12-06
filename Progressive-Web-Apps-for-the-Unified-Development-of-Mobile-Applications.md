# IEEE Citation
```tex
@inproceedings{Andreas2018ProgressiveWebApps,
author={A. Bi{\o}rn-Hansen and others},
title={Progressive Web Apps for the Unified Development of Mobile Applications},
booktitle={Web Information Systems and Technologies},
year={2018},
publisher={Springer International Publishing},
address={Cham},
pages={64--86},
isbn={978-3-319-93527-0}
}
```

# 概要
- Progressive Web Apps(PWA)は、オフラインファーストでWebアプリを開発できるようにする
  - 従来のWebアプリはインターネットに接続されていないと正しく機能しなかった
  - PWAはモバイル端末やパソコンなどの様々な端末上でダウンロード、インストール、オフラインでの利用を可能にする
- PWAでは、IndexedDBというブラウザベースのストレージエンジンを利用することで、アプリをオフラインで動作させられる
- 実装
  - www.reddit.com/r/Art/.json から画像とテキストを取得してアプリに表示
- パフォーマンステスト
  - アプリのインストールサイズ
  - アプリの最初のアクティビティが起動するまでの時間
    - Android Debug Bridgeのam_activity_launch_timeコマンドを使用して計測
  - アプリのアイコンをタップしてからツールバーがレンダリングされるまでの時間
    - 手動で計測するので、それぞれのアプリで10回行い、平均時間を計算
- PWAの特徴
  - 一部のIntentに対応
    - ホーム画面にインストールしているPWAのURLに、WebブラウザでアクセスするとWebページではなくPWAに遷移する仕組みに対応
- 今後の課題
  - オフラインファーストなWebアプリを構築するための方法を研究すること