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
