# セットアップマニュアル
* 注意事項（このページ）
* セットアップ（このページ）
* 困ったときは

# ※注意事項※
本来の用途とは異なる使い方になりますので、利用は自己責任でお願いします。

* HMD の落下による HMD の破損や、怪我に気を付けてください
* HMD を固定する際、本体に負荷をかけすぎると破損する恐れがあります
* Vive トラッカーなどと比較すると精度は低く、トラッキングが飛ぶこともあります
* この用途の為だけに Oculus Quest を買うのはオススメしません
(動かなくても責任取れません)

以上の事を理解した上で利用してください。


# セットアップ
## PC 側
* Steam と SteamVR のインストール
* [Virtual Motion Tracker](https://github.com/gpsnmeajp/VirtualMotionTracker) のインストール<br>
( インストール方法は [こちら](https://github.com/gpsnmeajp/VirtualMotionTracker/blob/master/docs/howto.md) )
* SteamVR の設定 → デバイス → Viveトラッカーを管理 → Viveトラッカーの管理 より、トラッカーの役割を設定<br>
/devices/vmt/VMT_0 : 腰<br>
/devices/vmt/VMT_1 : 左足<br>
/devices/vmt/VMT_2 : 右足<br>
![設定画面](https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_tracker.jpg)
* ファイアウォールの設定で UDP の 39570 ポートを開放

## Oculus Quest 側
### 本体の設定を変更する
* 設定 → デバイス → ジェスチャーコントロールとコントローラー の設定画面を開く
![設定画面](https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_gesture_01.jpg)
* 「手とコントローラーの自動切り替え」をOFF<br>
（ON の状態だと、コントローラーを地面に置いた際にハンドトラッキングが有効になってしまいます。そうするとアプリを起動していてもホームに戻ってしまうため、OFFにします）<br>
![設定画面](https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_gesture_02.jpg)
* **[任意]** 設定 → テスト機能 の設定画面にある「周囲確認ショートカット」をOFFにする<br>
（腰に取り付ける際に意図せず周囲確認ショートカットがONになってしまい、アプリが動かなくなってしまうことがあります。そのため、不要であればOFFにします）<br>
![設定画面](https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_shortcut_around.jpg)

### アプリをインストールする
* [ダウンロードページ](https://github.com/Unimakura/QuestTrackingSenderForVMT/releases) より apk ファイルをダウンロード
* ダウンロードした **QuestTrackingSenderForVMT.apk** を Oculus Quest 本体にインストール<br>(インストールには [SideQuest](https://sidequestvr.com/) を使うと便利です。参考サイトは [こちら](https://vracademy.jp/development/install_sidequest/) )

### アプリを起動する
* 提供元不明のアプリより **QuestTrackingSenderForVMT** を起動<br>
![thumbnail](https://pbs.twimg.com/media/ErsvaBnVgAEI1Km?format=jpg&name=small)
* IP の入力欄に PC の **ローカル IP** を入力<br>
(Port は 39570 のままで大丈夫です)<br>
![thumbnail](https://pbs.twimg.com/media/ErsvY_0VgAMCI3d?format=jpg&name=small)<br>
※入力する際に表示されるキーボードは、右コントローラーの Oculus ボタンで閉じることができます<br>
![キーボード](https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_keyboard.jpg)<br>
![Oculus ボタン](https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_oculusbutton.jpg)
* **START** ボタンを押す

# 動作確認
![thumbnail](https://pbs.twimg.com/media/ErS8ZYpVoAMTpAZ?format=jpg&name=360x360)<br>
このように **VMT** トラッカーが表示されれば動いています。

# Quest(頭) と Quest(腰) の位置調整
両方の右コントローラーを同時に持って、同時に Oculus ボタンを長押しする<br>
![位置調整](https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_position.jpg)
