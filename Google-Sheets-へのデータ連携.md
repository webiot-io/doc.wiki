## はじめに  
このチュートリアルでは、ウェビオのデータをGoogle Sheetsへリアルタイムに書き出す方法を紹介します。  
Google Sheetsにデータを貯めることで、ウェビオで集めたデータのグラフ化や分析を手軽に行えます。
本格的なシステムを作る前の評価やPoCにぜひご活用下さい。

## しくみ  
ウェビオから直接Google Sheetsへデータを投げることはできませんが、IFTTT(イフト)というウェブサービス(無料)を経由することで、ウェビオのデータをGoogle Sheetsに貯めることができます。

* 概念図   
    ウェビオ  
    ↓ (1)  
    IFTTT  
    ↓ (2)  
    Google Sheets  
  
## チュートリアル

### IFTTTアカウントの作成とWebhook URLの取得
> Webhook URLは、IFTTTにデータを送る際の送信先URLとなるものです。このURLは、一人一人違います。ここでは、あなたのWebhook URLをIFTTTの画面から取得する方法を説明します。

1. https://ifttt.com/ 右上の"Sign up"より、IFTTTに利用登録して下さい。Googleアカウントでログインしても、Facebookアカウントでログインしてもどちらでも構いません。  
2. IFTTTにログインできたら、上部の"Serch"で"Webhooks"を検索して下さい。  
3. "Service"欄の"Webhooks"をクリックします。
4. "Connect"をクリックします。するとページの右上に"Settings"というボタンが表示されます。
5. "Settings"をクリックします。
6. 表示されるWebhook用URLをメモ(どこかにコピペ)しておきます。
> このURLにアクセスすると、WebhookAPIの詳細をご覧いただけます。

### ウェビオのデータ連携設定
> 次に、ウェビオのデータをIFTTTに送る設定を行います。上記概念図の(1)の部分です。
1. [ウェビオコンソール](https://console.webiot.io/)にログインします。
2. 右側メニューの"データ連携"をクリックします。
3. "ルール追加"をクリックします。
4. "HTTP POST"を選択します。
5. 送りたいセンサーのデータ種別にチェックをつけて"次へ"。
6. 送信先URL　に、以下のようなURLを入力します。  
    https://maker.ifttt.com/trigger/webiot_test/with/key/***************
> webiot_test部分は、お好きな名前(イベント名)に変更して下さい
> *************** 部分は、前セクションでメモったWebhook用URLの最後の部分を入れて下さい。
7. BODY欄に、下記の文字列を入力します。この形式は、IFTTTの仕様に合わせたものです。  
    { "value1" : "{{datatype}}", "value2" : "{{value}}", "value3" : "{{unit}}" }

### IFTTTのレシピ作成






 

