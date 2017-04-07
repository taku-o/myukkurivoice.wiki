# 概要
ニコ生コメントビューアViqo(https://github.com/diginatu/Viqo)で取得したコメントを
MYukkuriVoiceで読み上げる際の設定方法について

# アプリ説明
## Viquo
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
アプリの開始時はアンテナは有効にはならないので、アプリを起動するたびにボタンを押す必要があります。
<img src="images/myv_wiki_viqo_myv_api_off_mark.png" width="400">
<img src="images/myv_wiki_viqo_myv_api_on_mark.png" width="400">

音声の再生は、一番下の設定が利用されます。
声の種類や、音量、早さはここで調整できます。
<img src="images/myv_wiki_viqo_myv_voice_set_mark.png" width="400">



