Logger API を利用し、ブラウザのコンソールや node.js の標準出力へテキストログを出力する。ログDBへの登録は行わない。

SampleApp1.js

	import { Logger } from '@chip-in/logger';
	
	// コンソールログのログレベルを設定し、インスタンスを取得
	Logger.setLogLevel('debug')
	logger = Logger.getLogger('v1.sampleApp.chip-in.net')
	
	const numInserts1 = 123;
	const inserts1 = "string123";
	
	logger.log(1, 'これはログメッセージです arg1=%d1 arg2=%1', [inserts1], [numInserts1],[],'ja-JP');
	logger.trace(2, 'これは trace レベルのログメッセージです');
	logger.debug(3, 'これは debug レベルのログメッセージです');


コンソール出力

	2018-08-29 11:21:45.234 v1.sampleApp.chip-in.net Log(1): これはログメッセージです arg1=123 arg2=string123
	2018-08-29 11:21:45.238 v1.sampleApp.chip-in.net Debug(3): これは debug レベルのログメッセージです

trace レベルのログは出力されない
