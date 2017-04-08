# 概要
ニコ生コメントビューアViqoで取得したコメントを  
MYukkuriVoiceで読み上げる際の設定方法について

# アプリ説明
## Viqo
* https://github.com/diginatu/Viqo
* クロスプラットフォームで動作する（もちろんMac環境でも動作する）ニコニコ生放送コメントビューアです。

## MYukkuriVoice
* https://github.com/taku-o/myukkurivoice
* コメントを音声再生するアプリ。Mac環境で動作する。

# MYukkuriVoice側の設定
MYukkuriVoiceのメニューから環境設定を開き、
<img src="images/myv_wiki_viqo_myv_menu.png" width="400">

APIサーバー機能を有効にします。  
設定更新後はMYukkuriVoiceの再起動が必要です。
<img src="images/myv_wiki_viqo_myv_sysconf_mark.png" width="400">

MYukkuriVoiceの画面にアンテナボタンが表示されるので、有効にしてください   
<img src="images/myv_wiki_viqo_myv_api_off_mark.png" width="400">
<img src="images/myv_wiki_viqo_myv_api_on_mark.png" width="400">

音声の再生は、一番下の設定が利用されます。  
声の種類や、音量、早さはここで調整できます。
<img src="images/myv_wiki_viqo_myv_voice_set_mark.png" width="400">

# Viqo側の設定
Viqo側でコメントなどが入力された際に、MYukkuriVoiceの処理を呼び出すように設定します。
<img src="images/myv_wiki_viqo_viqo_command.png" width="400">

それぞれ次のように設定すれば良いかと思います。
<font color="red" size="-1">(筆者注：コメント以外、正しく動くかの確認必要)</font>

```
放送開始時
curl -X POST -d "%newWakuName%が開始されました" http://localhost:8082/api/message

コメント受信時
curl -X POST -d "%comment% %userName%" http://localhost:8082/api/message

終了前
curl -X POST -d "この放送は%lastTime%分で終了します" http://localhost:8082/api/message

次枠移動時
curl -X POST -d "次枠：%wakuURL%" http://localhost:8082/api/message
```

Viqoの設定を行ったら忘れずに設定を保存しておきましょう。
<img src="images/myv_wiki_viqo_viqo_save_conf.png" width="400">

# 準備完了
これでViqoで読み込まれたコメントがMYukkuriVoiceで読み上げられるはずです。  
動作しない場合には、8082ポートが使用されていたり、利用できない可能性などが考えられます。  
MYukkuriVoiceの開発者モードを有効にして「Toggle Developer Tools」メニューを選択すると、問題の原因を特定できるかもしれません。