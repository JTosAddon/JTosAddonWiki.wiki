# アドオン作成手順

## Tools
### IPFUnpacker
* ipfファイルの暗号化/復号化に必要
* 展開機能は使わない

### IPFSuite
* ipfファイルの作成/展開に必要

### テキストエディタ
* UTF-8に対応してればなんでも
* luaエディタがあればいいけど慣れてるの使うのが一番

### luac5.1
* luacコマンドでlua文法チェックするのに必要
* luaエディタとかで文法チェックしてくれるものがあれば不要

### msys2
* grepコマンドとか使いたい人向け

### Developer Console
* 開発者向けToSアドオン
* ToS内でluaコードを書いて実行できる
* 実行するときはExecuteボタンじゃなくてEnter押す
* 各種UIのControlSet名を確認するのにも便利

## hello world
### luaファイル作成
* ファイル名は **hello.lua** とする
* 文字コードはSJISでもUTF-8でもOK
    * 日本語使うならUTF-8じゃないと化ける場面があるので注意
* ファイル内容は以下の一行だけ
```lua
CHAT_SYSTEM("hello world!");
```

### ipfファイル作成
* IPFSuiteを起動
* **New** を押して新規ipfを作成
* **New IPF** を選択して **New Container** を押す
* **Container Name** に **addon_d.ipf** と入力してOKまたはEnter
* **New IPF** を展開して **addon_d.ipf** を表示する
* **addon_d.ipf** コンテナを選択して **Add Folder** を押す
* **Folder Name** に **hello** と入力してOKまたはEnter
* **hello** フォルダを選択する
* **hello.lua** を右側のペイン(Name Size Typeって書いてあるとこ)に **ドラッグしてポイ**
* **Save** を押してファイル名を **hello.ipf** に変更して保存

### ipfファイル暗号化
* 以下の内容の **batファイル** を作成して **デスクトップ** に設置
    * ファイル名は **IPF encrypt.bat** とか適当でOK
    * 設置場所はデスクトップじゃなくてもOK
    * 文字コードはSJISにしとく
    * ipf_unpack,exeのパスは自分の環境に合わせてね

```bash
@echo off

"C:\IPFUnpacker\ipf_unpack.exe" %1 encrypt

::pause
exit
```

* 設置したbatファイルに **hello.ipf** を **ドラッグしてポイ**

### ipfファイル設置
* 暗号化した **hello.ipf** のファイル名先頭に雪だるま **☃** 等のUnicode文字を付加する
* TreeOfSaviorJP/dataに **作成したipfファイル** を設置
* ToSを起動してログイン後にチャット欄に **"hello world!"** って表示されれば成功

### デバッグとか
* TreeOfSaviorJP直下にluaファイルを設置しておくと、DevCon上からのdofile関数実行で読むことができる
    * 例: `dofile("..\\test.lua")`

### おまけ
* ON_INIT関数を使いたい場合はxmlが必要
* xml最小構成は以下の通り

```xml
<?xml version="1.0" encoding="UTF-8"?>
<uiframe name="remove_pump_recipe" x="0" y="0" width="0" height="0" create="open">
	<controls/>
</uiframe>
```

* 既存の関数の定義を変更したい場合は、同じ名前で関数を再定義するだけでOK
    * 再定義が成立する理由は以下の通り
```lua
// 普段これ使ってるけど
function FUNC_NAME(arg) ... end

// 実はこれと等価
FUNC_NAME = function(arg) ... end
```