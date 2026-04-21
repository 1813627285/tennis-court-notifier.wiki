#  データベース設計書 

## 1. データベース概要
本データベースは、都立公園テニスコート予約システムの空き情報を効率的に管理し、多ユーザーに対してパーソナライズされた通知を提供することを目的とする。



## 2. テーブル一覧 

| No | テーブル物理名 | テーブル論理名 | 概要 |
| :--- | :--- | :--- | :--- |
| 1 | `users` | ユーザーマスタ | ユーザーの基本情報および通知設定を管理 |
| 2 | `parks` | 公園マスタ | 監視対象となる都立公園の施設情報を管理 |
| 3 | `user_monitors` | 監視タスク | ユーザーが設定した希望日時・場所の条件を管理 |
| 4 | `raw_availability_stream` | 空き情報ストリーム | クローラーが取得した最新の空き状況を格納 |

---

## 3. テーブル定義詳細 

### 3.1 `users` (ユーザーマスタ)
| 物理名 | 論理名 | データ型 | 制約 | 備考 |
| :--- | :--- | :--- | :--- | :--- |
| `user_id` | ユーザーID | BIGINT | PK, AI | システム自動採番 |
| `username` | ユーザー名 | VARCHAR(50) | UQ, NN | ログイン用 |
| `password` | パスワード | VARCHAR(255) | NN | ハッシュ化して保存 |
| `email` | メールアドレス | VARCHAR(100) | - | 通知受信用 |
| `line_token` | LINEトークン | VARCHAR(128) | - | LINE Notify連携用 |
| `created_at` | 作成日時 | TIMESTAMP | DEFAULT NOW | |

### 3.2 `parks` (公園マスタ)
| 物理名 | 論理名 | データ型 | 制約 | 備考 |
| :--- | :--- | :--- | :--- | :--- |
| `park_id` | 公園ID | INT | PK | 都立予約システム固有ID |
| `park_name` | 公園名 | VARCHAR(100) | NN | 例：日比谷公園 |
| `park_code` | 公園コード | VARCHAR(20) | UQ | URLパラメータ等で使用 |
| `is_active` | 有効フラグ | BOOLEAN | DEFAULT TRUE | 監視対象とするか |

### 3.3 `user_monitors` (監視タスク)
| 物理名 | 論理名 | データ型 | 制約 | 備考 |
| :--- | :--- | :--- | :--- | :--- |
| `task_id` | タスクID | BIGINT | PK, AI | |
| `user_id` | ユーザーID | BIGINT | FK (users) | |
| `park_id` | 公園ID | INT | FK (parks) | |
| `target_date` | 希望日 | DATE | NN | |
| `start_hour` | 开始时间 | INT | NN | 0-23の整数 |
| `end_hour` | 结束时间 | INT | NN | 0-23の整数 |
| `is_enabled` | 有効フラグ | BOOLEAN | DEFAULT TRUE | 一時停止用 |

### 3.4 `raw_availability_stream` (空き情報ストリーム)
| 物理名 | 論理名 | データ型 | 制約 | 備考 |
| :--- | :--- | :--- | :--- | :--- |
| `stream_id` | ストリームID | BIGINT | PK, AI | |
| `park_id` | 公園ID | INT | FK (parks) | |
| `court_date` | 利用対象日 | DATE | Index | |
| `time_slot` | 时间段 | VARCHAR(20) | - | 例：09:00-11:00 |
| `is_available` | 空きフラグ | BOOLEAN | Index | TRUE=空きあり |
| `scraped_at` | 取得日時 | TIMESTAMP | Index | 鮮度管理用 |

---

## 4. インデックス設計 

* **`idx_availability_search`**: `raw_availability_stream` (`court_date`, `is_available`)
* **`idx_scraped_at`**: `raw_availability_stream` (`scraped_at`)

---



# 5.特記事項
データクレンジングとリソース最適化

即時削除: 通知が成功したタスク、または1時間を経過した古い空き情報データは、バッチ処理により自動的に物理削除されます。

メモリ管理: 大規模なクロールによるサーバーメモリの圧迫を防ぐため、データはメモリ上に保持せず、速やかにDBへ永続化し、処理後に解放する設計としています。


## 6. ER図 
```mermaid
erDiagram
    users ||--o{ user_monitors : "configures"
    parks ||--o{ user_monitors : "is monitored"
    parks ||--o{ raw_availability_stream : "produces"
    
    users {
        bigint user_id PK
        varchar username
        varchar email
        varchar line_token
    }
    
    parks {
        int park_id PK
        varchar park_name
        varchar park_code
    }
    
    user_monitors {
        bigint task_id PK
        bigint user_id FK
        int park_id FK
        date target_date
        int start_hour
        int end_hour
    }
    
    raw_availability_stream {
        bigint stream_id PK
        int park_id FK
        date court_date
        varchar time_slot
        boolean is_available
        timestamp scraped_at
    }