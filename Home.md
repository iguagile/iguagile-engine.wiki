## なぜやるか

現行の同期エンジンはVR世界で運用するには以下の問題があり，
iguagileはそれを解決することを目標とする

 * 実装が公開されており世界の公平性が保てること
 * VRに最適化されたオブジェクトの管理・制御・機構・権限委譲・同意プロセスがある
    - サーバーサイド権限管理機構
    - オブジェクト所有権の譲渡の同意フロー
    - 人体(IK)の座標制御を人に委譲することができる
       + Ex） 手をつなぐ時など
 

## 開発スコープ
  + Phase1 (prototype)
    * Unity環境での同期通信を実装する
    * WebSocket on TCPで実装する
    * プロトコル部分は変更容易なようにする
      - 通信の仕様は[こちら](https://github.com/iguagile/iguagile-engine/wiki/protocol)

  + Phase2
    * レイテンシーを意識してアーキテクチャを最適化する
    * QUIC上でgRPCを用いた通信に変更する
       - ただしgRPCのシリアライズのオーバヘッドに耐えられない場合は生のバイナリとする

## 仕様
  + アーキテクチャ
    * iguagile-unity-sdk
      - C#
    * iguagile-engine
      - go
      - WebSocket のバイナリメッセージで実装する
         - PHASE2でgRPCに載せる 
    * ミドルウェア
      - Pub/Sub by Redis (or https://github.com/JohnSully/KeyDB?)
      - Docker 

## ブランチ
  + master
    - 本番リリース
  + develop
    - 開発環境リリース
  + prototype
    - Phase1で使用する production readyではない実装

* 開発フロー
  + Pull Requestベース

