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
> Webhook URLは、IFTTTにデータを送る際の送信先URLとなるものです。
> あなたのIFTTTアカウントに紐づけるため、個別のURLが必要です。
>　 ここでは、あなたのWebhook URLをIFTTTの画面から取得する方法を説明します。

1. https://ifttt.com/ 右上の"Sign up"より、IFTTTに利用登録して下さい。Googleアカウントでログインしても、Facebookアカウントでログインしてもどちらでも構いません。  
2. IFTTTにログインできたら、上部の"Serch"で"Webhooks"を検索して下さい。  
3. "Service"欄の"Webhooks"をクリックします。
4. "Connect"をクリックします。するとページの右上に"Settings"というボタンが表示されます。
5. "Settings"をクリックします。
6. 表示されるWebhook用URLをメモします。




### ウェビオのデータ連携設定


### IFTTTのレシピ作成






 

