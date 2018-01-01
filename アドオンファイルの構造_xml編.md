アドオンファイルを作るとき、アドオン名なフレーム(ウィンドウのようなもの)を1個作ることができます。  
それに情報を書き込んだり、あるいは設定ウィンドウにしてしまったりするのですが、そのための最低限の方法をここで説明したいと思います。

xmlファイルの書き方は次の3通りがあります。

1. [**中に配置するコントロール(各種部品)の内容もきちんと書いてしまう**](#コントロールも記述する場合)
    * 一般的な方法ですが、xmlファイルの記述が大変。
    * 修正するたびにパッケージする必要があり、デバッグが大変。
    * 結構な割合のアドオンが該当
1. [**xmlファイルとしてはベース枠だけを用意する記述で、残りはluaファイルで動的に作成して用意する**](#ベース枠だけ用意する場合)
    * luaファイルは長くなるが、デバッグが容易
    * Experience Viewer Exが該当
1. [**フレームは使わないので、表示もさせないようにする**](#フレームを表示させない場合)
    * 最小構成でOKなので簡単
    * DontDecomposeMeが該当

以下にそれぞれの場合の記述を説明していきます。

## フレームを表示させない場合

この場合は最小構成でOKです。  
最小構成の場合は次のようになります。

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<uiframe name="addonsample" x="0" y="0" width="10" height="10" create="open">
  <controls/>
</uiframe>
```

name属性(`name="addonsample"`)のaddonsampleはアドオン名の小文字にしてください。これがこのアドオンのフレームの名前になります。

ちなみに、最小構成よりもう少し情報を記載したものが次のようになります。  
DontDecomposeMeのものをサンプルとして掲載します。

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<uiframe name="dontdecomposeme" x="0" y="0" width="10" height="10">
  <frame fasthide="true" layout_gravity="left top"/>
  <input moveable="false" hittestframe="false"/>
  <layer layerlevel="10"/>
  <draw drawframe="false" drawtitlebarframe="false" drawtitlebar="false"/>
  <option closebutton="false" hideable="false"/>
<controls/>
</uiframe>
```

フレームのXMLに記載する各属性の説明は[**このページの下部**](#フレームの設定に使用する属性の説明)に記載します。

## ベース枠だけ用意する場合

次のような記載になります。フレームに対する動作を設定する以外は前項とだいたい同じです。
BetterPickQueueのものをサンプルとして掲載します。

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<uiframe name="betterpickqueue" x="0" y="250" width="400" height="120">
  <frame title="Better Pick Queue" fasthide="true" snapclient="true" snapframe="true"  layout_gravity="right botttom"/>
  <input moveable="true" hittestframe="true" moveintitlebar="false" hittest="true"/>
  <layer layerlevel="31"/>
  <draw drawframe="true" drawtitlebarframe="false" drawtitlebar="false"/>
  <skin frameskin="chat_window"/>
  <option visible="true" alwaysVisible="true" closebutton="false" hideable="false" autoopen="true"/>
<controls/>
</uiframe>
```

フレームのXMLに記載する各属性の説明は[**このページの下部**](#フレームの設定に使用する属性の説明)に記載します。

## コントロールも記述する場合

この場合は、前項の最後にある`<controls>`タグの中身を記述していきます。  
DurNoticeMiniのメイン側フレームのものをサンプルとして掲載します。  
なお、コントロールの追加に関するXMLの記述は後に詳しく記載します。

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<uiframe name="durnoticemini" x="0" y="0" width="144" height="17">
  <frame fasthide="true" layout_gravity="left top" margin="10 30 0 0" keyboardselectframe="false"/>
  <input moveable="true" moveintitlebar="false" hittestframe="true" hittest="true"/>
  <layer layerlevel="61"/>
  <draw drawframe="false" drawtitlebarframe="false" drawtitlebar="false"/>
  <option visible="true" alwaysVisible="true" closebutton="false" hideable="false" autoopen="true"/>
  <script OpenScp="TOUKIBI_DURMINI_UPDATE_ALL" LBtnUpScp="TOUKIBI_DURMINI_END_DRAG" RBtnDwScp="TOUKIBI_DURMINI_CONTEXT_MENU" lostFocusScp="TOUKIBI_DURMINI_LOSTFOCUS" MouseMoveScp="TOUKIBI_DURMINI_MOUSEMOVE"/>
  <controls>
    <groupbox name="pnlBase" rect="0 0 144 17" margin="0 0 0 0" layout_gravity="left top" draw="true" hittestbox="false" resizebyparent="false" scrollbar="false" skin="systemmenu_vertical"/>
    <picture name="Pic1" parent="pnlBase" rect="0 0 16 16" margin="1 0 0 0" layout_gravity="left center" changecursor="false" hittest="false" image="mon_info_melee" stretch="true"/>
    <richtext name="Dur1" parent="pnlBase" rect="0 0 24 16" margin="10 1 0 0" layout_gravity="left center" format="{#DDAA55}{ol}{b}{s14}%s{/}{/}{/}{/}" textalign="right center" resizebytext="false" hittest="false" param1="opValue" param1_def="--"/>
    <picture name="Pic2" parent="pnlBase" rect="0 0 16 16" margin="36 0 0 0" layout_gravity="left center" changecursor="false" hittest="false" image="durminiicon_shield" stretch="true"/>
    <richtext name="Dur2" parent="pnlBase" rect="0 0 24 16" margin="45 1 0 0" layout_gravity="left center" format="{#DDAA55}{ol}{b}{s14}%s{/}{/}{/}{/}" textalign="right center" resizebytext="false" hittest="false" param1="opValue" param1_def="--"/>
    <gauge name="Gauge1" parent="pnlBase" rect="0 0 69 7" margin="0 -4 2 0" skin="durmini_green" inverse="false" point="70" layout_gravity="right center" hittest="false"/>
    <gauge name="Gauge2" parent="pnlBase" rect="0 0 69 7" margin="0 4 2 0" skin="durmini_green" inverse="false" point="70" layout_gravity="right center" hittest="false"/>
  </controls>
</uiframe>
```

## フレームの設定に使用する属性の説明

各属性は次のようになります。

|属性名|内容|
|---|---|
|name|このアドオンのフレームの名称|
|x, y|このフレームの位置<br>しかし、`Layout_gravity`が`"left top"`の場合のみ有効。他の場合は挙動が変わります。|
|width, height|このフレームの幅と高さ|
|fasthide|よくわかっていません|
|snapclient|`true`にするとフレームがToSのウィンドウ枠に吸着する・・・らしいけど実感なし|
|snapframe|`true`にするとフレームが他のフレームに吸着しそう・・・だけどよくわかっていません|
|layout_gravity|フレームの位置座標をフレームのどこにするかの指定<br>`left`, `center`, `right`と`top`, `center`(多分), `bottom`からそれぞれ選択して記述する<br>`"left top"`で左上側|
|movable|`true`にするとドラッグドロップで移動できます|
|hittestframe|`false`にするとマウスでクリックしても反応しません。ドラッグもできません。|
|moveintitlebar|`true`にすると、タイトルバーを掴まないとフレームが移動できなくなります。|
|layerlevel|99までの整数で指定。数字が大きいほど他のフレームよりも上に表示されます。|
|drawframe|`false`にするとフレームを表示しなくなります。|
|drawtitlebarframe|`false`にするとフレームのタイトルバー用のフレームを表示しなくなります。|
|drawtitlebar|`false`にするとフレームのタイトルバーを表示しなくなります。|
|frameskin|フレームのベース枠に用いるスキン名を設定します。|
|visible|`true`を設定すると何もしなくてもフレームが表示された状態になります|
|alwaysVisible|`true`を設定すると、ムービーモードになっても消えなくなります。|
|closebutton|`true`にするとフレームのタイトルバーに閉じるボタンが表示されます。|
|hideable|`false`にすると、`frame:showwindow(0)`でフレームを非表示にできなくなります。|
|autoopen|よくわかっていません|
|OpenScp|フレームが開かれたときに実行されるスクリプトを指定|
|LBtnUpScp|フレームでマウスの左ボタンが離されたときに実行されるスクリプトを指定|
|RBtnDwScp|フレームでマウスの右ボタンが押されたときに実行されるスクリプトを指定|
|lostFocusScp|lostFocusと言いながら、マウスがフレームの外に出たときに実行されるスクリプトを指定|
|MouseMoveScp|フレーム上でマウスが動いたときに実行されるスクリプトを指定|
