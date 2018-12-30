Welcome to the iguagile-engine wiki!

* 開発スコープ
  + Phase1
    * Unity環境での同期通信を実装する
    * TCPでのWebSocketで実装する
    * プロトコル部分は変更容易なように抽象化する
  + Phase2
    * レイテンシーを意識してアーキテクチャを最適化する

* 仕様
  + アーキテクチャ
    * Unity SDK 
      - C#
    * 基盤実装
      - go
      - protocol buffer on websocket(?)
         - FW
            - https://github.com/olahol/melody
    * ミドルウェア
      - Pub/Sub by Redis
      - Docker 
  + Phase1

* ブランチ
  + master
    - 本番リリース
  + develop
    - 開発環境リリース

* 開発フロー
  + Pull Requestベース
