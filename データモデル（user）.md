# データモデル


| DB項目名 | JSON項目名 | データの内容 | 定義 | 補足|
| :--- | :--- | :--- | :---: | :--- |
| id | id |  キー項目 uuid | [UUID](https://www.postgresql.jp/document/9.3/html/datatype-uuid.html) | firebaseに登録されているユーザID |
| name | name | 名前 | varchar | |
| theme| theme| テーマ | varchar | "system" or "light" or "dark" |
| time_zone | timeZone | タイムゾーン | 型は今後検討 | |
