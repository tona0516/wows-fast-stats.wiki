# 戦闘開始してもデータが表示されない
戦闘開始時に生成されるリプレイファイルがインストールフォルダの所定の場所に生成されていない可能性があります。  
このアプリでは`<World of Warshipsインストールフォルダ>/replays/tempArenaInfo.json`の生成時にその情報を利用してデータ取得を行っているため、そのファイルが存在しなければ非戦闘状態とみなします。

以下の観点でご確認ください。
- ASIAサーバ以外でプレイしている
  - 現在ASIAサーバのみ対応しています。要望があればEUやNAに対応します
- World of Warshipsインストールフォルダが間違っていないか
- 戦闘開始時に`<World of Warshipsインストールフォルダ>/replays/tempArenaInfo.json`が生成されているか
- 過去の`preferences.xml`の修正が影響を及ぼしていないか
  - 参考: [[How to] UPDATE 0.8.3以降のリプレイの設定等について - 一般的なディスカッション - World of Warships Official Asia Forums](https://forum.worldofwarships.asia/topic/34195-how-to-update-083%E4%BB%A5%E9%99%8D%E3%81%AE%E3%83%AA%E3%83%97%E3%83%AC%E3%82%A4%E3%81%AE%E8%A8%AD%E5%AE%9A%E7%AD%89%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6/)


# プレイヤーの配色について
[WoWS Stats & Numbers - Personal Rating](https://asia.wows-numbers.com/personal/rating)に基づいています。  
このアプリでは以下のような配色となっています。

| スキル        | レンジ      | 色                                                      | 
| ------------- | ----------- | ------------------------------------------------------- | 
| bad           | 0 ~ 750     | ![a41200](https://placehold.co/15x15/a41200/a41200.png) | 
| below-average | 750 ~ 1100  | ![a34a02](https://placehold.co/15x15/a34a02/a34a02.png) | 
| average       | 1100 ~ 1350 | ![a38204](https://placehold.co/15x15/a38204/a38204.png) | 
| good          | 1350 ~ 1550 | ![518517](https://placehold.co/15x15/518517/518517.png) | 
| very-good     | 1550 ~ 1750 | ![2f6f41](https://placehold.co/15x15/2f6f41/2f6f41.png) | 
| great         | 1750 ~ 2100 | ![04436d](https://placehold.co/15x15/04436d/04436d.png) | 
| unicum        | 2100 ~ 2450 | ![232166](https://placehold.co/15x15/232166/232166.png) | 
| super-unicum  | 2450 ~ 9999 | ![531460](https://placehold.co/15x15/531460/531460.png) | 

# プレイヤー名の隣のチェックボックスについて
そのプレイヤーの成績をチーム平均算出に含めるかどうかを表しています。  
チェックのON/OFF時にチーム平均の再計算を行います。

## ユースケース
- 自分を除いたチーム平均を知りたい

## 詳細
- ON/OFF情報はアプリ終了時まで保持されます
  - OFFにしたプレイヤーが次回戦闘に存在する場合、最初からOFFの状態になっています
- 以下の操作を行うことで、再度算出に含めることができます
  - チェックをONにする
  - アプリを再起動する
