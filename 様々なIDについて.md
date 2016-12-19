# 様々なIDについて

## IES
クライアント内データベースみたいなもの。  
敵のステータスからスキルから大体なんでもコレに書いてある。  
CSV形式のiesファイルと属性が対応してる  
xxClsみたいな変数の正体は大体コレ  
ClassIDとClassNameのどちらかを主キーにしてる場合が多い  
これを調べたい場合はIESファイルをあさるか、[tosgbase](https://tos.neet.tv/)で検索すると良い  
型はtableで　ClassID , ClassName , Nameなどのキーをよく使う

ここで1つ例を確認してみよう　[タルト](https://tos.neet.tv/items/645268)　を開こう    
`itemObj`がタルトだとすれば
```
itemObj.Name => タルト
itemObj.ClassID => 645268
itemObj.ClassName => misc_talt
```
となる

## GUID
ゲーム内のユニークIDの略だと思う。  
xxObjみたいな変数になっていることが多い  
アイテムに割り振られてる模様。  
型はnumberで10桁ぐらいの数値である  
売り買いなどのアイテムの送信にはこのIDが使用される  
アイテム関連のアドオンは、GUIDとIESを変換して混乱する  

ここで1つコードを見てみよう
```
 local itemObj = GetIES(inventoryItem:GetObject());
 local IESID = inventoryItem:GetIESID();
```
どちらもよくにているが実際には異なる  
上はIESを取得するもので下がGUIDを取得するものだ  
つまり、上はtable型で下はnumber型だ
完全ではないがIESとIESIDは別物だという認識を持っていると良い

## handle
ゲーム内のPC、NPC、モンスターなどの出演者に割り振られた数字  

## actor
PC、NPC、モンスターなどのオブジェクトそのもの。  
handleから変換して取得する  
かかっているバフの参照とかはこれを使う  

## AID
アカウント固有のID

## CID
キャラクター固有のID
