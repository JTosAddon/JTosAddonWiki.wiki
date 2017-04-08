# 外部画像ファイルの組み込み
外部の画像を自身のアドオンに組み込みたい場合、次の2通りの方法があります。
- ローカルな画像　：自アドオンの自フレーム内でのみ表示できます
- グローバルな画像：他のフレームやコンテキストメニューなどにも表示できます
  
## ローカルな画像の組み込み方
chicori様提供  

### 必要なもの
- sknファイル ( [アドオン名].skn  :下に示すxmlの書式に従って記述したもの )
- 画像ファイル ( 複数OK  bmp, jpg, png, tga など )  
画像ファイルの縦横を2の累乗にする必要があるかはまだ試していないので不明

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

書き方・使い方はページ下部で説明します

## グローバルな画像の組み込み方

### 必要なもの
- sknファイル ( [アドオン名].<span style="color:red;">**xml**</span>  :下に示すxmlの書式に従って記述したもの )  
<span style="color:red;">拡張子が違うので注意</span>。既存のファイル名と競合しないようにも注意。
- 画像ファイル ( 複数OK  bmp, jpg, png, tga など )  
画像ファイルの縦横を2の累乗にする必要があるかはまだ試していないので不明

```
構成  
 ┬ addon_d.ipf
 │    └ [アドオン名]
 │         ├ [アドオン名].lua
 │         └ [アドオン名].xml  (フレーム内容を記述)
 │
 └ ui.ipf
      ├ baseskinset
      ├    └ [アドオン名].xml  (sknファイルの内容を記述)
      │
      └ skin
           ├ hoge1.tga(bmp,jpg,png,tga...)
           └ hoge2.tga(bmp,jpg,png,tga...)
```

書き方・使い方はページ下部で説明します

***

## sknファイルの書き方
xmlの書式で書きます。既存のオブジェクトとの名前の競合に注意してください。 (特にグローバルで使用する場合)
``` xml
<?xml version="1.0" encoding="UTF-8"?>
<skinset name="[スキンセットの名前]">
    <imagelist category="[イメージリスト名]">
        <image name="[イメージ名]" file="\skin\hoge1.tga" imgrect="0 0 100 100" />
        <image name="[イメージ名]" file="\skin\hoge1.tga" imgrect="0 0 200 200" />
    </imagelist>
</skinset>
```
- \<skinset\> (複数×)
    - name属性: スキンセットの名前

- \<imagelist\> (複数OK)
    - category属性: イメージリストの名前

- \<image\> (好きなだけ記述)
    - name属性: 実際に呼び出されるイメージ名
    - file属性: ファイルの存在する場所を指定 (xxx.ipfがルートディレクトリになります)
    - imgrect属性: イメージの切り出す位置を指定します (left, top, width, height)

#### 補足:ゲージを追加したい場合
sknファイルを下のようにskinlistを追加します
``` xml
<?xml version="1.0" encoding="UTF-8"?>
<skinset name="[スキンセットの名前]">
    <skinlist category="gauges">
        <skin name="[ゲージ名]" texture="\skin\hoge2.tga">
            <img name="bgleft" imgrect="0 0 3 6" />
            <img name="bgmiddle" imgrect="3 0 44 6"/>
            <img name="bgright" imgrect="47 0 3 6"/>
            <img name="barleft" imgrect="0 6 3 6"/>
            <img name="barmiddle" imgrect="3 6 44 6"/>
            <img name="barright" imgrect="47 6 3 6" />
        </skin>
    </skinlist>
    <imagelist category="[イメージリスト名]">
        <image name="[イメージ名]" file="\skin\hoge1.tga" imgrect="0 0 100 100" />
        <image name="[イメージ名]" file="\skin\hoge1.tga" imgrect="0 0 200 200" />
    </imagelist>
</skinset>
```
- \<skinlist\> (複数OK)
    - category: gauges (オブジェクト名が入る模様)

- \<skin\> (好きなだけ記述)
    - name属性: ゲージ名
    - texture属性: 切り出す対象の画像を指定 (xxx.ipfがルートディレクトリになります)

- \<img\> (各要素1個ずつ)
    - name属性: 次の6つのみ
        - bgleft : 背景の左端
        - bgmiddle : 背景の残り部分
        - bgright : 背景の右端
        - barleft : 前景の左端
        - barmiddle : 前景の残り部分
        - barright　 : 前景の右端
    - imgrect属性: イメージの切り出す位置を指定します (left, top, width, height)

描画は描く長さが決まったら左端・右端と描かれた後残りが描かれる模様。
角丸に作っておくと、50％の時でも前景の右端は角が丸く描かれます。

***

## 使い方

### objPic (ui::CPicture型) でイメージを呼び出す方法
```
objPic:SetImage("[イメージ名]");
```
### 文字列の中に組み込む方法
```
CHAT_SYSTEM("{img socket_slot_check 24 24} チェックマークだよ")

{img [イメージ名] width, height}  と指定してください。
```
