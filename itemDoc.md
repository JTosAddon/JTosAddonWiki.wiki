# 主な関数


### `session.GetInvItemList()` 
* 戻り値(table)：  
* インベントリにあるアイテムを取得しテーブルで返す

#### テーブル操作
### `Head() `
* 返り値（number）：  
* インベントリにあるアイテムの最初のインデックスを返す  

### `Tail() `
* 返り値（number）：  
* インベントリにあるアイテムの最後のインデックスを返す  

### `IsValidIndex(index) `
* 返り値（bool ）： 
* index(number)：インベントリにあるアイテムのインデックス  
* 指定indexのアイテムが存在するか  

### `InvalidIndex(n) `
* 不明  

### `Next(index) `
* 返り値（number）：  
* index(number)：インベントリにあるアイテムのインデックス  

*
### `Prev(index) `
* 返り値（number）：  
* index(number)：インベントリにあるアイテムのインデックス  

### `Element(index) `
* 返り値  
* index(number)：インベントリにあるアイテムのインデックス  

### `Count() `
* 返り値（number）：



```
....[GetObject]=function :C function
....[GetIESID]=function :C function
......[type]=function :C function
......[price]=function :C function
......[isNew]=function :C function
......[prop]=function :C function
......[invIndex]=function :C function
......[fromWareHouse]=function :C function
......[object]=function :C function
......[isLockState]=function :C function
......[count]=function :C function
```