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
### `ShowWindow(1 or 0)`
  * frameの表示・非表示  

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