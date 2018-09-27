Logger API ではテキスト形式のログを出力する機能とログをアップローダに送る機能を提供する。

## メソッド
Logger クラスはの以下のメソッドを提供する。

|メソッド名|機能|
|---|---|
|getLogger|FQDN を指定してログを出力するためのインスタンスを取得する|
|setLogLevel|テキスト形式のログの出力のレベルを数値または英語名で設定する。デフォルトは3である。|
|setMaxStringLength|文字列を切り詰めるしきい値を設定する。0は切り詰めを行わない。デフォルトは1024である。|
|attachUploader|アップローダに接続する（以降のログはアップローダでコアノードにアップロードされるようになる)|


getLogger で取得したlogger のインスタンスは以下のメソッドを提供する。各メソッドは、メッセージ、文字列引数列、整数引数列、日時引数列、言語を指定する。メッセージ以外は省略可能である。

|メソッド名|機能|
|---|---|
|critical|致命的エラーのログを出力する|
|error|システムエラーのログを出力する|
|warn|警告のログを出力する|
|log|ログレベルが「ログ」であるログを出力する|
|info|動作記録のログを出力する|
|debug|デバッグログを出力する|
|trace|トレースログを出力する|

以下にコード例を示す。

	import { Logger } from '@chip-in/logger'
	
	Logger.setLogLevel('debug')
	logger = Logger.getLogger('v1.sampleApp.chip-in.net')
	
	..
	// まだ attachUploader されていないので、このログはコンソールに出るだけ
	logger.log(126, 'これはログメッセージです arg1=%d1 arg2=%1', [inserts1], [numInserts1],[],'ja-JP')
	...
	Logger.attachUploader(resourceNode)
	...
	// コンソールに出るとともにアップロードされる
	logger.error(245, 'This is Error message arg1=%t1 arg2=%1', [inserts1], [], [timeInserts1]) 


## 呼び出しエラー
メソッド呼び出しエラー時の動作は以下のとおり。

|メソッド|返却値|呼び出しエラー内容|動作|
|---|---|---|---|
|getLogger|null|引数 FQDN がない|error ログを出力し、logger のインスタンス null を返却する。ログを出力することはできない|
|setLogLevel|-|引数 logLevel がない、または 1 ～ 7 の数値や英語名でない|debug ログでエラーを出力するが、デフォルト 3 が指定されたとみなして処理を続行する|
|setMaxStringLength|-|引数 maxStringLength がない、または 0 以上の整数でない|debug ログでエラーを出力するが、デフォルト 1024 が指定されたとみなして処理を続行する|
|attachUploader|-|引数 resourceNodeがない、または LogUploader のサービスが見つからないか複数ある|errorログを出力し、LoggerException を投げる。処理は続行されない|
|critical 他|-|引数 code がない、または 0 以上の整数でない|debug ログでエラーを出力。該当ログは出力されない|
|〃|-|引数 message がない、または文字列が指定されていない|debug ログでエラーを出力。該当ログは出力されない|
|〃|-|引数 inserts が配列でない、または各要素が文字列でない|debug ログでエラーを出力するが処理は続行する。テキストログには、"\_\_Invalid_String\_\_" が埋め込まれる。ログがアップロードされる場合は、ログ収集サーバ側でも warnログを出力し、DB 格納値は null となる|
|〃|-|引数 numInserts が配列でない、または各要素が整数でない|debug ログでエラーを出力するが処理は続行する。テキストログには、"-2147483648" が埋め込まれる。ログがアップロードされる場合は、ログ収集サーバ側でも warnログを出力し、DB 格納値は null となる|
|〃|-|引数 timeInserts が配列でない、または各要素が日付形式でない|debug ログでエラーを出力するが処理は続行する。テキストログには、"Invalid Date" が埋め込まれる。ログがアップロードされる場合は、ログ収集サーバ側でも warnログを出力し、DB 格納値は null となる|
|〃|-|引数 language が文字列でない|debug ログでエラーを出力。該当ログは出力されない|

