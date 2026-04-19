# テニスコート通知システム (Tennis Court Notifier)

## 1. 開発背景 
東京都内のテニスコートは人気があります、予約は難しいです。
キャンセル待ちの空き情報を早く知るために、本システムを開発します。


## 2. 要件定義 
監視対象: 東京都スポーツ施設予約システム


機能:
ユーザーのログインと新規登録
お気に入りの名と予約時間の設定
コートの状態を定期巡回し、お気に入りのコートに空きがあれば、ユーザーにメールで通知します


## 3. 技術スタック 
Language: Java 17
Framework: Spring Boot 3.x
Database: MySQL 8.0
Libraries: Jsoup (Scraping), Spring Mail (Notification)
Build Tool: Maven


## 4. ドキュメント
[[基本設計 - Requirements_Detail]]
[[DB設計 - Database_Schema]]
[[API仕様 - API_Definition]]