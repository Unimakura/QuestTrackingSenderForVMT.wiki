# セットアップマニュアル
* はじめに（このページ）
* セットアップ（このページ）
* [装着例](https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/Wearing)
* [困ったときは](https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/FAQ)

# はじめに
## **※注意事項再び※**
本来の用途とは異なる使い方になりますので、利用は自己責任でお願いします。

* Vive トラッカーなどと比較すると精度は低く、トラッキングが飛ぶこともあります
* HMD の落下による HMD の破損や、怪我に気を付けてください
* HMD を固定する際、本体に負荷をかけすぎると破損する恐れがあります
* この用途の為だけに Oculus Quest を買うのはオススメしません
(動かなくても責任取れません)

以上の事を理解した上で利用してください。


# セットアップ
## PC 側
* Steam と SteamVR のインストール
* [Virtual Motion Tracker](https://github.com/gpsnmeajp/VirtualMotionTracker) のインストール<br>
( インストール方法は [こちら](https://github.com/gpsnmeajp/VirtualMotionTracker/blob/master/docs/howto.md) )
* SteamVR の設定 → デバイス → Viveトラッカーを管理 → Viveトラッカーの管理 より、トラッカーの役割を設定<br>
/devices/vmt/VMT_0(HMD) : 腰<br>
/devices/vmt/VMT_1(左手) : 左足<br>
/devices/vmt/VMT_2(右手) : 右足<br>
<a target="_blank" rel="noopener noreferrer" href="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_tracker.jpg"><img src="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_tracker.jpg" width="300px"></a>
* ファイアウォールの設定で UDP の 39570 ポートを開放

## Oculus Quest 側
### 本体の設定を変更する
* 設定 → デバイス → ジェスチャーコントロールとコントローラー の設定画面を開く<br>
<a target="_blank" rel="noopener noreferrer" href="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_gesture_01.jpg"><img src="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_gesture_01.jpg" width="300px"></a>
* 「手とコントローラーの自動切り替え」をOFF<br>
（ON の状態だと、コントローラーを地面に置いた際にハンドトラッキングが有効になってしまいます。そうするとアプリを起動していてもホームに戻ってしまうため、OFFにします）<br>
<a target="_blank" rel="noopener noreferrer" href="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_gesture_02.jpg"><img src="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_gesture_02.jpg" width="300px"></a>
* **[任意]** 設定 → テスト機能 の設定画面にある「周囲確認ショートカット」をOFFにする<br>
（腰に取り付ける際に意図せず周囲確認ショートカットがONになってしまい、アプリが動かなくなってしまうことがあります。そのため、不要であればOFFにします）<br>
<a target="_blank" rel="noopener noreferrer" href="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_shortcut_around.jpg"><img src="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_shortcut_around.jpg" width="300px"></a>

### アプリをインストールする
* [ダウンロードページ](https://github.com/Unimakura/QuestTrackingSenderForVMT/releases) より apk ファイルをダウンロード
* ダウンロードした **QuestTrackingSenderForVMT.apk** を Oculus Quest 本体にインストール<br>(インストールには [SideQuest](https://sidequestvr.com/) を使うと便利です。参考サイトは [こちら](https://vracademy.jp/development/install_sidequest/) )

### アプリを起動する
* 提供元不明のアプリより **QuestTrackingSenderForVMT** を起動<br>
<a target="_blank" rel="noopener noreferrer" href="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_startapp.jpg"><img src="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_startapp.jpg" width="300px"></a>
* IP の入力欄に PC の **ローカル IP** を入力<br>
(Port は 39570 のままで大丈夫です)<br>
<a target="_blank" rel="noopener noreferrer" href="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_ip.jpg"><img src="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_ip.jpg" width="300px"></a><br>
※入力する際に表示されるキーボードは、右コントローラーの Oculus ボタンで閉じることができます<br>
<a target="_blank" rel="noopener noreferrer" href="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_keyboard.jpg"><img src="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_keyboard.jpg" height="200px"></a>
<a target="_blank" rel="noopener noreferrer" href="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_oculusbutton.jpg"><img src="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_oculusbutton.jpg" height="200px"></a>
* Send/s は1秒間の送信量です。72のままで大丈夫です。<br>
(72, 36, 18, 9 に切り替え可能です)
* **START** ボタンを押す

### オプション
<a target="_blank" rel="noopener noreferrer" href="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_option.jpg"><img src="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_option.jpg" width="300px"></a>
* スムーズモード<br>
トラッカーのブレを抑えます。処理の都合上、カーブ状に移動した場合は少し内側を移動してるようなトラッキングになります。
* 異常なブレを抑える<br>
特定の速度以上の場合、その値を捨てることで異常なブレを抑える仕組みです。効果はイマイチです。
* ロストをごまかす<br>
Questのカメラがコントローラーを見失い、トラッキングがロストするとトラッカーが空中にロックされてしまうことがあります。<br>
その状態で且つコントローラーが動いている場合のみ、トラッキングを立ち位置に落とすことでロストをごまかす機能です。<br>
<b>※HMDを腰の前面につけ、右コントローラーを右足、左コントローラーを左足としている前提ですので、それ以外の場合はOFFにしてください。</b>

# 動作確認
<a target="_blank" rel="noopener noreferrer" href="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_checkvmt.jpg"><img src="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_checkvmt.jpg" width="300px"></a><br>
このように **VMT** トラッカーが表示されれば動いています。<br>
<a target="_blank" rel="noopener noreferrer" href="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_check_tracker.jpg"><img src="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_check_tracker.jpg" width="300px"></a><br>
HMDを被るとSteamVRの画面でこのようにトラッカーを確認することができます。

# トラッカーとして扱う Quest を装着する
[装着例](https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/Wearing)

# Quest(頭) と Quest(腰) の位置調整
両方の右コントローラーを同時に持って、同時に Oculus ボタンを長押しする<br>
<a target="_blank" rel="noopener noreferrer" href="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_position.jpg"><img src="https://github.com/Unimakura/QuestTrackingSenderForVMT/wiki/images/setup_position.jpg" width="300px"></a>
