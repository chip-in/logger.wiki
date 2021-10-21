## ログDBのスキーマ
ログDBはメッセージマスタテーブル、セッションテーブル、ログテーブルの3つのテーブルからなる。ログテーブルにはメッセージマスタテーブル、セッションテーブルへの外部キーを保持することで、メッセージの文字列やリソースノードの属性は持たない。これにより、ログの保存にかかるコストを低減する。

### メッセージマスタテーブル
メッセージマスタテーブルは以下の項目からなる。

|項目名|英語名|型|説明|
|---|---|---|---|
|FQDN|fqdn|varchar(63)|メッセージの名前空間を示すFQDN|
|コード|code|INTEGER|名前空間内で一意となるメッセージのコード番号|
|言語|language|char(5)|メッセージの言語（ex. en-US, ja-JP）|
|メッセージ|message|TEXT|メッセージの文字列|

FQDN、コード、言語がキーであり、多重登録は上書きとなる。

### セッションテーブル
Logger の属性が登録されるテーブルで以下の項目からなる。

|項目名|英語名|型|説明|
|---|---|---|---|
|接続ID|session_id|char(8)|接続ごとに Logger API が付与する6バイトの乱数をbase64エンコードしたもの|
|開始日時|start_time|TIMESTAMP|セッションを開始した日時（ミリ秒精度、クライアント側時刻）|
|ノードクラス名|node_class|varchar(63)|ノードクラスの名称|
|ノード名|node_name|varchar(63)|リソースノードの一意な名称（コンテキストオブジェクトに設定されている場合のみ、属性名未定）|
|ユーザID|uid|varchar(63)|コンテキストオブジェクトのnet.chip-in.uidの値|
|組織ID|org|varchar(63)|コンテキストオブジェクトのnet.chip-in.orgの値|
|デバイスクラス|dev|varchar(63)|コンテキストオブジェクトのnet.chip-in.devの値|
|ユーザエージェント|ua|varchar(255)|ブラウザの場合User-Agentヘッダの値、node.js の場合、node --version の出力|
|登録日時|registered_time|TIMESTAMP|セッションが登録された日時（ミリ秒精度、サーバ側時刻）|
|時刻差分|time_offset|INTEGER|開始時刻と登録時刻の差分（ミリ秒)|
|送信元IP|remote_address|varchar(15)|セッション登録時にコアノードに到達したときの送信元IPアドレス|
|送信元ポート番号|remote_port|varchar(15)|セッション登録時にコアノードに到達したときの送信元ポート番号|

接続IDがキーであり、多重登録は上書きとなる。

### ログテーブル
ログテーブルは以下の項目からなる。

|項目名|英語名|型|説明|
|---|---|---|---|
|接続ID|session_id|char(8)|接続ごとに Logger API が付与する6バイトの乱数をbase64エンコードしたもの|
|開始日時|start_time|TIMESTAMP|最初の事象が発生した日時|
|集約数|merge_count|INTEGER|事象が発生した回数（集約されていなければ1)|
|終了日時|end_time|TIMESTAMP|最後の事象が発生した日時（集約されていなければ開始日時と同じ値)|
|FQDN|fqdn|varchar(63)|メッセージの名前空間を示すFQDN|
|コード|code|INTEGER|名前空間内で一意となるメッセージのコード番号|
|レベル|level|INTEGER|ログのレベル|
|文字列1|string1|TEXT|文字列型の引数の中で1個目に現れた引数|
|文字列2|string2|TEXT|文字列型の引数の中で2個目に現れた引数|
|文字列3|string3|TEXT|文字列型の引数の中で3個目に現れた引数|
|文字列4|string4|TEXT|文字列型の引数の中で4個目に現れた引数|
|日時1|timestamp1|TIMESTAMP|日時型の引数の中で1個目に現れた引数|
|日時2|timestamp2|TIMESTAMP|日時型の引数の中で2個目に現れた引数|
|日時3|timestamp3|TIMESTAMP|日時型の引数の中で3個目に現れた引数|
|日時4|timestamp4|TIMESTAMP|日時型の引数の中で4個目に現れた引数|
|整数1|integer1|INTEGER|整数型の引数の中で1個目に現れた引数|
|整数2|integer2|INTEGER|整数型の引数の中で2個目に現れた引数|
|整数3|integer3|INTEGER|整数型の引数の中で3個目に現れた引数|
|整数4|integer4|INTEGER|整数型の引数の中で4個目に現れた引数|
|メッセージ|message|TEXT|引数埋め込み済みメッセージ<br>サポートバージョン：ログ収集サーバ chipin/log-aggregate-server:0.1.1(-rc.0)　～|

