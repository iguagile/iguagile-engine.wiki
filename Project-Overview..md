Welcome to the iguagile-engine wiki!

* 開発スコープ
  + Phase1
    * Unity環境での同期通信を実装する
    * WebSocket のバイナリメッセージで実装する
    * プロトコル部分は変更容易なようにする
      - 通信の仕様は[こちら](https://github.com/iguagile/iguagile-engine/wiki/protocol)
  + Phase2
    * レイテンシーを意識してアーキテクチャを最適化する
    * QUIC上でgRPCを用いた通信に変更する
       - ただしgRPCのシリアライズのオーバヘッドに耐えられない場合は生のバイナリとする

* 仕様
  + アーキテクチャ
    * iguagile-unity-sdk
      - C#
    * iguagile-engine
      - go
      - WebSocket のバイナリメッセージで実装する
         - PHASE2でgRPCに載せる 
    * ミドルウェア
      - Pub/Sub by Redis
      - Docker 

* ブランチ
  + master
    - 本番リリース
  + develop
    - 開発環境リリース

* 開発フロー
  + Pull Requestベース
