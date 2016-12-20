# 主な関数
## `ui.GetFrame(frameName)`
## `ui.ToggleFrame("indunplus");`
## `frameObj:GetChild("childName")`
## `GET_CHILD(frameObj, "childName", "ui::type")`
## `GET_CHILD_RECURSIVELY(frameObj, "childName", "ui::type");`
## `frameObj:CreateControl(type,name,x,y,w,h)`
## `frameonj:CreateOrGetControl(type,name,x,y,w,h)`
## `tolua.cast(frameObj,"ui::type")`

# 主な型の関数

## Frame

表示関連

___
### `ShowWindow(1 or 0)`
* frameの表示・非表示  

### `ToggleFrame()`
* frameの表示・非表示を切り替える

### `Resize(w,h)`
* frameの大きさを変更する

___
### `SetPos(x,y)`
* 座標(x,y)にフレームの位置を変更する

#### `MoveFrame(x,y)`
* 現在地よりフレーム位置を(x,y)だけ平行移動させる

子要素関連
___
#### `GetChild(ChildName)`
* ChildName(string):子要素の名前
* 名前がChlidNameの子要素を取得

#### `GetChildRecursively(ChildName);`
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


## GroupBox  


## RichText
### `SetText({option}string{/})`
 * 文字列を埋め込む  
#### option
    * {#FFFFFF} 文字色指定  
    * {s16}文字サイズ指定  
    * {@st41} スタイルシート指定（色とかサイズ一括。stylesheet.xmlに定義あり）

## Icon

## Slot

## Button


## frame要素で扱える型 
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