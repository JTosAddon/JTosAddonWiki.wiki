ToSのアドオンはipfファイルと言うファイルにパッケージングされています。  
そのため、そのパッケージを作ったり解いたりできないと話が始まりません。  
ここではそのための手段を紹介します。

* [オーソドックスな方法](#オーソドックスな方法)
* [面倒な人向け](#面倒な人向け)
* [ipfの中身を覗きたい時](#中身を覗きたいだけの時)

## オーソドックスな方法

### 用意するもの

* [IPFUnpacker](https://github.com/r1emu/IPFUnpacker)
    * ipfファイルの暗号化・復号化を行うために必要です
* [IPFSuite](http://www.tosbase.com/downloads/IPF_Suite.zip.html)
    * ipfファイルの中身を見たり、ipfファイルを新しく作成するときに必要です。

## 面倒な人向け

Windowsユーザーであれば、Windowsの見た目でフォルダーとファイル名を指定するだけでipfファイルの作成・開梱が簡単にできるツールがあります。

* [analysisjp/libipfのページ](https://github.com/analysisjp/libipf)

簡単で非常に楽です。  
ただし、**フォルダー名やファイル名に英数字以外を使わないように**注意です。

## 中身を覗きたいだけの時

[**IPFBrowser**](https://github.com/exectails/IPFBrowser)なるものが存在します。(要Visual Studio)  
パッチ内に何が入っているかを確認したり、IESファイルの中身を確認したりする時に非常に便利です。

雑でごめんなさい。