**VTube Studio** をお試しいただきありがとうございます!! <3

アプリに関して助けが必要な場合は、Discordまでお問い合わせください。

* [Discord](https://discord.gg/vtubestudio)
* [Twitter](https://twitter.com/VTubeStudio)
* [Mail](mailto:denchi@denchisoft.com)
* [Website](https://denchisoft.com)

## 基本
VTube Studio は [iPhone/iPad](https://apps.apple.com/us/app/vtube-studio/id1511435444), [Android](https://play.google.com/store/apps/details?id=com.denchi.vtubestudio), [macOS](https://store.steampowered.com/app/1325860/VTube_Studio/) および [Windows](https://store.steampowered.com/app/1325860/VTube_Studio/) で利用可能なアプリです。 このアプリはスマートフォンやウェブカメラを使用してあなたの顔をトラッキングし、それに基づいて[Live2D Cubism モデル](https://www.live2d.com/)を動かします。 3Dモデルはサポートしていません。 モデルはスマホで直接表示するか、フェイストラッキングデータをスマホからローカルネットワーク経由でPC/MacにストリーミングすることでPC上で表示されます。

**VTUBE STUDIOはLIVE2D モデルのみをサポートします。VROID/VRMはサポートしていません。[VSEEFACEのような別のアプリを使用してください。 VTUBE STUDIOを使用すると、高品質のiOSトラッキングを使用してVSEEFACEでモデルをコントロールすることができます](https://github.com/DenchiSoft/VTubeStudio/wiki/Sending-data-to-VSeeFace/)。**

<br/>

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/vts_basic_setup_detail_small.png|alt="Basic VTS Setup"]]

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/hint_top.png]]
[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/bunny_point.png|alt="重要なぽポイント!!"|height=59px|width=189px]]<br/>
純粋にトラッキングの質だけで見ると、**iOS \> Webcam \> Android** となります

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/hint_bottom.png]]

## どこでダウンロードできますか?

VTube Studioを実行するには、スマートフォンアプリ (AndroidまたはiOS) および/または Steamのデスクトップアプリ(WindowsまたはmacOS)をダウンロードする必要があります。ウェブカメラのみを使用する場合は、スマートフォンアプリは必要ありません。

[[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/download_steam.png|width=220px]]](https://store.steampowered.com/app/1325860/VTube_Studio/)
[[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/download_iphone.png|width=220px]]](https://apps.apple.com/us/app/vtube-studio/id1511435444)
[[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/download_android.png|width=220px]]](https://play.google.com/store/apps/details?id=com.denchi.vtubestudio)

* **デスクトップ(Steam)**
  * Windows/macOS: https://store.steampowered.com/app/1325860/VTube_Studio/
* **スマートフォン**
  * iOS: https://apps.apple.com/us/app/vtube-studio/id1511435444
  * Android: https://play.google.com/store/apps/details?id=com.denchi.vtubestudio

## 有料版はありますか? なぜ購入する必要がありますか?
FAQセクションの["VTube Studioの購入方法は?"](https://github.com/AilurusKuma/VTubeStudio/wiki/FAQ)をご確認ください。


## 対応端末  (iPhone/Androidでのトラッキング)
VTube Studioを実行するには、PC (Windows7以降)またはMax (10.14 Mojave以降)と、VTuber Studioスマーフォンアプリに対応したスマーフォン/タブレットが必要です。VTube Studioは拡張現実フレームワークであるMocap4Face (Android向け, Alter社製)とARKit (iOS向け, Apple社製)を使用しています。

### 対応端末:
* **Android**
  * 最新のAndroid端末であれば動作するはずです。古い端末はサポートされていない場合があります。
* **iOS**
  * FaceIDに対応したiPhoneまたはiPad
    * iPhone X, XR, XS (無印およびMax)
    * iPhone 11, 12またはそれ以降 (無印, ProおよびPro Max),
    * iPad Pro (第3, 第4世代以降)
  * また、FaceIDを搭載していないが、Apple A12 (またはそれ以降の) Bionic Chipを搭載したデバイスにも対応しています。
    * iPhone SE 2020
    * iPad (第8世代)

## 対応端末 (ウェブカメラトラッキング)
どんなウェブカメラでも大丈夫ですが、画質が良いほどトラッキングも良くなります。一般的に、視線や瞬きを十分にトラッキングするには、1280x720以上の解像度が推奨されます。フレームレートは15-30FPSで十分です。一部のユーザからは、デジタル一眼レフカメラの使用時に問題が発生したと報告されています。