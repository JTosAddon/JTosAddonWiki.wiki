# 概要
アドオンで使用が想定されるアイテムに関する関数及び要素について解説する．  
各アイテムには２種類のユーザーデータが存在する．  
インベントリ（所持している）アイテムに関するユーザーデータ（以下インベントリアイテム要素と称する）．  
item.iesから生成されたユーザーデータ（以下アイテム要素と称する）．  
初めにそれぞれのユーザーデータについて解説し、その後それらを取得し扱う関数について解説する．  

# インベントリアイテム要素

## インベントリアイテム要素で扱える関数および値
```
[GetObject]:function
[GetIESID]:function
[type]:number
[price]:number
[isNew]:number
[prop]:number
[invIndex]:number
[fromWareHouse]:
[object]:
[isLockState]:
[count]:number

```
## 主な要素

### `:GetObject()`
* インベントリアイテム要素からアイテム要素を取得するときに使用する.  
`local obj = GetIES(invItem:GetObject())`

## `:GetIESID()`
* 返り値（number）： インベントリアイテムのGUIDを返す.  

## `.type`
* 返り値（number）： インベントリアイテムのIESIDを返す.  
`local obj = GetClassByType("Item", invItem.type)`

## `.count`
* 返り値（number）： インベントリアイテムの個数を返す.  

## `.invIndex`
* 返り値（number）： インベントリアイテムリストのインデックスを返す.インベントリアイテムリストについては下記参照

# アイテム要素扱える値

```
[ClassID]:
[Weight]:
[ItemStar]:
[UseLv]:
[MaterialPrice]:
[Price]:
[PriceRatio]:
[SellPrice]:
[RepairPriceRatio]:
[MaxStack]:
[Scale]:
[DropSoundTime]:
[DeadBreakRatio]:
[NumberArg1]:
[NumberArg2]:
[ItemCoolDown]:
[BelongingCount]:
[LifeTime]:
[ItemLifeTimeOver]:
[SkillType]:
[SkillLevel]:
[ClassName]:
[Name]:
[ItemType]:
[Journal]:
[GroupName]:
[EquipXpGroup]:
[MergeTable1]:
[MergeClass1]:
[MergeTable2]:
[MergeClass2]:
[MergeTable3]:
[MergeClass3]:
[ToolTipScp]:
[ItemGrade]:
[TooltipImage]:
[Icon]:
[ReqToolTip]:
[TooltipValue]:
[Desc]:
[DropSound]:
[EquipSound]:
[InOutScp]:
[Script]:
[Destroyable]:
[ShopTrade]:
[UserTrade]:
[RefreshScp]:
[DropStyle]:
[StringArg]:
[Usable]:
[PreCheckScp]:
[Consumable]:
[UseAnim]:
[ClientScp]:
[ParticleName]:
[UseTx]:
[CoolDown]:
[CoolDownGroup]:
[AllowDuplicate]:
[NotExist]:
[LogoutSave]:
[PVPMap]:
[ItemLifeTime]:
[Reinforce_Type]:
[FileName]:
[CustomToolTip]:
[ClassType]:
```

## 主な要素
## `.ClassID`
* 戻り値(number)：アイテムのClassIDを返す  
* 例：`645268`

## `.ClassName`
* 戻り値(string)：アイテムのClassNameを返す．
* 例：`misc_talt` 

## `.Name`
* 戻り値(string)：アイテムの名前を返す．各クライアントによって自動で翻訳される．
* 例：`タルト` 

## `.Icon`
* 戻り値(string)：アイテムのアイコン名を返す．
* 例：`30_item_ore_talt` 
    `icon:SetImage(cls.Icon)`のような形で使用する

# インベントリアイテム要素の取得方法
インベントリアイテム要素の取得方法についてはいくつか存在する．  
取得したいアイテムについてわかっている情報や実行したい操作によって関数を変えるとよい．  
1. `session.GetInvItemList()`
    * インベントリアイテムリストを取得し、それらを次々と眺めていくことで目的のアイテムを見つける関数
    * 様々な箇所に使われているため、アドオンを作ろうと調べたときによく目にするだろう．  
    ### 利点
    * サンプルコードが多い
    * 複数のアイテムを探索したいときに便利
    ### 欠点
    * コードが長くなる
2. `session.GetInvItemByName(ClassName)`

    * 取得したいアイテムのClassNameを知っている場合に有効
    ### 利点
    * コードが短い
    * ClassNameが調べやすいので使い勝手が良い(tosbaseなどで検索可能)
# 主な関数
## `session.GetInvItemList()` 
* 戻り値(table)：  
* インベントリにあるアイテムを取得しテーブルで返す

#### テーブル操作
### `:Head() `
* 返り値（number）：  
* インベントリにあるアイテムの最初のインデックスを返す  

### `:Tail() `
* 返り値（number）：  
* インベントリにあるアイテムの最後のインデックスを返す  

### `:IsValidIndex(index) `
* 返り値（bool ）： 
* index(number)：インベントリにあるアイテムのインデックス  
* 指定indexのアイテムが存在するか  

### `:InvalidIndex() `
* 最後のインデックスの次の値を返す．while文で使用する
```
    while itemList:InvalidIndex() ~= index do
        local invItem = itemList:Element(index);
        local obj = GetIES(invItem:GetObject());     
        index = itemList:Next(index);
    end
```


### `:Next(index) `
* 返り値（number）：  
* index(number)：インベントリにあるアイテムのインデックス  


### `:Prev(index) `
* 返り値（number）：  

### `:Element(index) `
* 返り値 (userdata)  
* index(number)：インベントリにあるアイテムのインデックス  
* 指定インデックスのインベントリアイテム要素を返す  

### `:Count() `
* 返り値（number） 
* アイテムリストの個数を返す

