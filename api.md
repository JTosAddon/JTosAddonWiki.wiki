## acutil

### `acutil.addThousandsSeparator(number)`
* 返り値（string）  
* 数値を3桁毎にカンマ区切りした文字列を返す  

### `acutil.tostring(var)`
* 返り値（string）  
* 引数を文字列にして返す  
* bool型のtrueやfalse,nilなどを文字列に変換する時に使用する  

### `acutil.getStatPropertyFromPC(typeStr, statStr, pc)`
* プレイヤーのステータスを返す  
* ジョブ基礎値や振った値、ボーナスなどを取得できる  

### `acutil.textControlFactory(attributeName, isMainSection)`
* 例えばSPRは内部でMMAとなっている   
* そうした文字列を変換するが、ITos用   

### `acutil.getItemRarityColor(itemObj)`
* 返り値（string）：カラーコード(FFFFFFなど)  
* アイテムのIESObjectを与えるとレアリティに応じたカラーコードが帰る  

### `acutil.setupHook(newFunction, hookedFunctionStr)`
* newFunction(function)：自分が新しく作成した関数  
* hookedFunctionStr（string）：置き換える関数の **文字列**  
* すでに存在する関数に自作の関数などを上書きする  
* 元の関数は`_G['HOGE_OLD']`のように_OLDを加え保存される
* 下記のものと同じ 
```
HOGE_HOOK = function()end
_G['HOGE_OLD'] = _G['HOGE']
_G['HOGE'] = HOGE_HOOK
```

### `setupEvent(myAddon, functionNameAbs, myFunctionName)`
* myAddon：ON_INITなどの引数にあるaddon  
* functionNameAbs（string）：紐付けられる関数名  
* myFunctionName（string）：紐付ける関数名  
* 自作の関数を既存の関数が呼び出された時に、同時に呼び出すように紐付ける  


### `acutil.saveJSON(path, tbl)`
* null  

### `acutil.loadJSON(path, tblMerge, ignoreError)`
* null  

### `acutil.slashCommand(cmd, fn) `
* cmd（string）：関数を呼び出すためのコマンド`'/dev'`のように書く  
* fn：コマンドが入力した時に呼び出される関数  
* /コマンドを登録する，関数にはstring型の引数を設定しておく  

## cwAPI

