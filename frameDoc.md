# 主な関数
### `ui.GetFrame(FrameName)`
* null  

### `ui.ToggleFrame("FrameName");`
* null  

### `FrameObj:GetChild(ChildName)`
* null  

### `GET_CHILD(FrameObj, ChildName, "ui::CType")`
* 返り値：  

### `GET_CHILD_RECURSIVELY(FrameObj, ChildName, "ui::CType");`
* 返り値：  

### `tolua.cast(FrameObj,"ui::type")`
* null  

### `FrameObj:CreateControl(type,Name,x,y,w,h)`
* 返り値：  
* type(string)：slotなど，全て小文字，詳細はframe要素で扱える型を参照  
* Name(string)：オブジェクトの名前，兄弟に同じ名前があることは好ましくない  
* FrameOnjの子要素として、座標(x,y)に幅：w 高さ：h　Frameを作成する  

### `FrameObj:CreateOrGetControl(type,Name,x,y,w,h)`
* 返り値：  
* type(string)：slotなど，全て小文字，詳細はframe要素で扱える型を参照  
* Name(string)：オブジェクトの名前，兄弟に同じ名前があることは好ましくない  
* FrameOnjの子要素として、座標(x,y)に幅：w 高さ：h　のFrameを作成又は取得する  

___

# 主な型(type)の関数

## Frame

表示関連

___
### `ShowWindow(1 or 0)`
* frameの表示・非表示  

### `ToggleFrame()`
* frameの表示・非表示を切り替える

### `Resize(w,h)`
* frameの大きさを変更する

### `SetPos(x,y)`
* 座標(x,y)にフレームの位置を変更する

### `MoveFrame(x,y)`
* 現在地よりフレーム位置を(x,y)だけ平行移動させる

子要素関連
___
### `GetChild(ChildName)`
* ChildName(string):子要素の名前
* 名前がChlidNameの子要素を取得

### `GetChildRecursively(ChildName);`
* ChildName(string):子要素の名前
* 名前がChlidNameの子要素を再帰的に取得

###  `RemoveAllChild()`
* frameの全子要素を削除する

### `GetChildCount()`
* 返り値：number
* 子要素の数を取得し、numberで返す

### `RemoveChild()`
* 

### `GetChildByIndex(n)`
* 返り値：Object
* n番目の子要素を取得する

### `RemoveChildByIndex(n)`
* n番目の子要素を削除する

___
## GroupBox  

___
## RichText
### `SetText({option}massage{/})`
* massage(string):出力したい文字列
* 文字列を埋め込む
* {option}{/}で囲むことでサイズなどを指定できる 

#### option
* {#FFFFFF} 文字色指定
* {s16} 文字サイズ指定
* {b} bold
* {i} Italic
* {ds} dropShadow
* {ol} outLine
* {@st41} スタイルシート指定（色とかサイズ一括。stylesheet.xmlに定義あり）

### ex) `frame:SetText("{#FF0000} {s20} hogehoge {/}{/}")`

___
## Icon

___
## Slot

___
## Button

___
# frame要素で扱える型 
```
[AddOnTimer]
[AdvListBox]
[AnimPicture]
[Button]
[ChatFrame]
[CheckBox]
[Collection]
[ContextMenuFrame]
[ControlSet]
[ControlSetInfo]
[DetailListBox]
[DropList]
[EditControl]
[FadeManager]
[FlowText]
[Frame]
[Gauge]
[Grid]
[GroupBox]
[Icon]
[ImageItem]
[Indicator]
[InfoGauge]
[ListBox]
[NumUpDown]
[Object]
[Page]
[PageController]
[Picasa]
[PicasaCategory]
[PicasaItem]
[Picture]
[Queue]
[RadioButton]
[RichText]
[ScrollBar]
[ScrollText]
[SlideBar]
[Slot]
[SlotFolder]
[SlotSet]
[StaticText]
[TabControl]
[TabDropList]
[TextView]
[TooltipFrame]
[Tournament]
[TreeControl]
[UICommand_Force]
[WebPicture]

```