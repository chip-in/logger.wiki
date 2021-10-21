Logger API を利用し、ブラウザのコンソールや node.js の標準出力へテキストログを出力する。またログDBにバルク転送して保存する。
ログ収集サーバの設定については、[[ログ収集サーバ]] を参照


SampleApp2.js

	import { Logger } from '@chip-in/logger';
	import { LogUploader } from '@chip-in/logger'
	
	// コンソールログのログレベル・しきい値を設定し、インスタンスを取得
	Logger.setLogLevel('debug')
	Logger.setMaxStringLength(5);
	logger = Logger.getLogger('v1.sampleApp.chip-in.net')
	
	const numInserts1 = 123;
	const inserts1 = "string123";
	
	...
	
	// ResourceNode を指定して LogUploader のサービス登録を行う（ここでは resourceNode は作成済みとする）
	LogUploader.registerServiceClasses(resourceNode);
	
	// アップローダに接続する
	Logger.attachUploader(resourceNode)
	...
	// コンソールに出るとともにアップロードされる
	logger.log(1, 'これはログメッセージです arg1=%d1 arg2=%1', [inserts1], [numInserts1],[],'ja-JP');
	logger.trace(2, 'これは trace レベルのログメッセージです');
	logger.debug(3, 'これは debug レベルのログメッセージです');

SampleApp2.yml

	name: sampleApp2
	serviceEngines:
	
	# LogUploader
	- class: LogUploader
	  metadata:
	#
	# By specifying the following attribute values explicitly, you can change the upload parameter value.
	#
	    uploaderParameters:
	       logLevelFilter: 4
	       maxStringLength: 8
	#      maxBufferingSize: 10000
	#      maxLatency: 600
	#      mergeThreshHold: 1000

コンソール出力

	2018-08-29 11:21:45.234 v1.sampleApp.chip-in.net Log(1): これはログメッセージです arg1=123 arg2=strin..(4char truncated)
	2018-08-29 11:21:45.238 v1.sampleApp.chip-in.net Debug(3): これは debug レベルのログメッセージです

1. trace レベルのログは出力されない
1. string1 は 5 文字で切り詰め

ログDB

	logdb=> select start_time, merge_count, end_time, level, integer1, string1 from logs;
	         start_time         | merge_count |          end_time          | level | integer1 | string1 
	----------------------------+-------------+----------------------------+-------+----------+---------------------------
	 2018-08-29 02:21:45.234+00 |           1 | 2018-08-29 02:21:45.234+00 |     4 |      123 | string12..(1char truncated)

1. debug, trace レベルのログは出力されない(Logger APIとは独立)
1. string1 は 7 文字で切り詰め (Logger API とは独立)

