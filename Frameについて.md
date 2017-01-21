# Frameについて

# 型
## frame  
UIの大枠で、一意の名前が必要。

## groupbox
入れ子のframeみたいなもの

## richtext
文字表示UIで、`{ } 文字列 { / }`で修飾を指定する

### 主な修飾
* {#FFFFFF} 文字色指定
* {s16}文字サイズ指定
* {@st41} スタイルシート指定（色とかサイズ一括。stylesheet.xmlに定義あり）

ex)`{#0000FF}{s16}ほげほげ{/}{/}` ⇒ [ほげほげ]()

## icon
スキルやアイテムのアイコンを表示させる

## slot
スキルやアイテムなどを入れることが出来る  
クイックスロットや装備スロットなど

他にもGauge(ゲージ)やImageItemなどがあるが割愛させてもらう  
ページの最後にframeで使える要素について抽出したものを載せておく 

# frameの操作について
frameは子要素と親要素が存在する  
例えばhogeフレームは
```
hoge--icon
    |-groupbox--slot
              |-richtext
```
で構成されているとすればiconとgroupboxがhogeの子であり 
slotとrichtextがgroupboxの子である  
これを知っておくことがUI設計ではかなり重要になる  

## GetFrameについて
#### `ui.GetFrame(frameName)`

ex)
```
local bar = ui.GetFrame('hoge')
```  
bar変数にnameがhogeのフレームのオブジェクトを代入する  
基本的にはON_INITの引数かこの関数にてframeの取得を行う

## GET_CHILDについて
#### ` frameObj:GetChild("childName")`
#### ` GET_CHILD(frameObj, "childName", "ui::type")`
#### `GET_CHILD_RECURSIVELY(frameObj, "childName", "ui::type");`
ex)
```
local foo = GET_CHILD(bar, "baz", "ui::CRichtext")
local foo = bar:GetChild("baz")
```
子要素を取得するには3つの方法がある  
上記のプログラムはどちらも変数fooにbarフレームの子要素で名前がbazのオブジェクト代入するものである  
少し混乱するかもしれないが  
フレームの構成は hoge--baz このようになっており  
それぞれの変数は　bar == hoge ,  foo == baz　を指している

違いはそれぞれframe型として子要素の取得(型特有の関数が呼び出せない)  
型を指定して子要素を取得する(型特有の関数を呼び出せる)  
上の取得を再帰的に行う  

## 要素の作成について
#### `frameObj:CreateControl(type,name,x,y,w,h)`
#### `frameonj:CreateOrGetControl(type,name,x,y,w,h)`

ex)
```
foo = bar:CreateOrGetControl('richtext','baz',0,0,100,20)
```
frameObjの子要素を作成した後そのobjを返す関数  
どちらも殆ど同じ意味を持つが、すでに子要素が作成されている場合は下を使うほうが良いだろう  
しかし、上を使わなければいけない必要性はほとんどない


##画像の取り扱い
自前で用意した画像をTOS内で使う場合は、以下のxml構文で記述した拡張子sknを用意する。  
クライアントluaで参考になるもの
ui.lua/fixframe/newcredit  
```
構成  
hoge ┬ hoge.lua
     ├ hoge.xml
     ├ hoge.skn
     ├ hoge1.jpg(bmp,jpg,png,tga...)
     └ hoge2.jpg(bmp,jpg,png,tga...)
```

hoge.skin　※表示区域をrectで指定する。
```
<?xml version="1.0" encoding="UTF-8"?>
<skinset name="スキンセットの名前">
    <imagelist category="イメージリストネーム">
        <image name="イメージネーム" file="hoge\hoge1.jpg" imgrect="0 0 100 100" />
        <image name="イメージネーム" file="hoge\hoge2.jpg" imgrect="0 0 200 200" />
    </imagelist>
</skinset>
```

hoge.lua でイメージネームを呼び出す
```
hoge:SetImage("イメージネーム");
```