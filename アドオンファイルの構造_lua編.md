アドオンのluaファイルはだいたいのものは次の構造になっています。

* [ヘッダー部](#ヘッダー部)
* [変数・定数宣言部](#変数・定数宣言部)
* [プログラム本体](#プログラム本体)
* [イベント受け取り部](#イベント受け取り部)
* [ON_INIT部](#ON_INIT部)

いかにそれぞれについて説明していきます。

## ヘッダー部

下のソースがヘッダー部になります。

``` lua
local addonName = "BuffCounter";
local verText = "1.17";
local autherName = "TOUKIBI";
local addonNameLower = string.lower(addonName);

local SettingFileName = "setting.json"

_G['ADDONS'] = _G['ADDONS'] or {};
_G['ADDONS'][autherName] = _G['ADDONS'][autherName] or {};
_G['ADDONS'][autherName][addonName] = _G['ADDONS'][autherName][addonName] or {};

local Me = _G['ADDONS'][autherName][addonName];
BuffCounter = Me;
```

最後の行にある `BuffCounter = Me;` という宣言に注目してください。BuffCounterという変数はMeを参照させるようにする一文ですが、この時、BuffCounterという変数はグローバル領域に宣言されてしまいます。つまり、もし既存のプログラムと同じ名称だった場合はアウトです。

黎明期のアドオンは、このようなグローバル領域に平然と宣言をするものが割りと多かったのですが、今のアドオンの多数は、上に示すコードのようにグローバル領域に直接宣言することを避けるようになっています。

コードの6～8行目がそのためのコードであり、9行目のMeの宣言により、Meは

``` lua
_G.ADDONS.TOUKIBI.BuffCounter
```

と同じことになります。これであれば同じBuffCounterでも作者(autherName)が変われば別の領域に変わるので名前の競合が起こりにくくなるわけです。

最後の行はあまり好ましくはないのですが、Developper Consoleでデバッグの補助を容易にするためにわざとグローバル領域に変数を宣言しています。

## 変数・定数宣言部

ここはタイトルの通り、アドオンに使用する変数を宣言する場所です。  
私は、設定項目をここに宣言はしない人なのですが、設定項目をここに宣言しても問題ありません。

BuffCounterの場合の例を載せておきます。

``` lua
-- ***** 変数の宣言と設定 *****
Me.SettingFilePathName = string.format("../addons/%s/%s", addonNameLower, SettingFileName);
Me.Loaded = false;

-- テキストリソース
local ResText = {
  jp = {
    Menu = {
      Title = "{#006666}===== Buff Counterの設定 ====={/}"
    , UpdateNow = "{#FFFF88}今すぐ更新する{/}"
    , FixPosition = "位置を固定する"
    , ResetPosition = "位置をリセット"
    ... 省略

    }
  }
};
Me.ResText = ResText;
```

## プログラム本体

タイトルの通り、アドオンの中心となるプログラムを記述しています。  
各アドオンの専用の処理以外にも次のような処理もここに記載します。

* 設定の読み込み・保存のメイン処理
* 自フレームの内容更新
* 右クリックメニューの作成

## イベント受け取り部

ここには、前章で少し出したイベントの受け取り部分を記述します。
受け取るイベントは、次の項目のON_INIT部で設定するのですが、そこで、イベントのおこぼれをもらったり、横取りしたりした物の行き先がここに記述した部分になります。  
よく書き込む処理は次のようなものがあります。

* フレームのドラッグ・ドロップの処理
* 右クリックメニューの項目選択後の処理
* スラッシュコマンドの受け取り処理
* タイマーによる一定時間ごとの処理


## ON_INIT部

アドオンのluaの中でもっとも重要な部分になります。

``` lua
function アドオン名の大文字_ON_INIT(addon, frame)
```

で開始する関数で、マップの切り替わりやチャンネル変更時、そして初回ロード時に1回だけ実行されます。
この中に記載するのは主に次のようなことです。

* 設定の読み込み
* イベントの登録と横取りの設定
* スラッシュコマンドの設定 (使う場合だけ)
* フレームの状態の設定

実際の内容は後の章で詳しく説明しますが、BuffCounterのON_INIT部を例として載せておきます。

``` lua
function BUFFCOUNTER_ON_INIT(addon, frame)

  -- 設定の読み込み
  if not Me.Loaded then
    Me.Loaded = true;
    LoadSetting();
  end
  if Me.Settings.DoNothing then return end

  -- イベントを登録する
  addon:RegisterMsg('BUFF_ADD', 'TOUKIBI_BUFFCOUNTER_UPDATE');
  addon:RegisterMsg('BUFF_REMOVE', 'TOUKIBI_BUFFCOUNTER_UPDATE');
  addon:RegisterMsg('BUFF_UPDATE', 'TOUKIBI_BUFFCOUNTER_UPDATE');
  addon:RegisterMsg('GAME_START', 'TOUKIBI_BUFFCOUNTER_ON_GAME_START');
  addon:RegisterMsg("TOKEN_STATE", "TOUKIBI_BUFFCOUNTER_TOKEN_ON_MSG");
  Me.setHook("BUFF_TIME_UPDATE", Me.BUFF_TIME_UPDATE_HOOKED);
  Me.setHook("ICON_USE", Me.ICON_USE_HOOKED);

  -- タイマーをセットする
  Me.timer_update = GET_CHILD(ui.GetFrame("buffcounter"), "timer_update", "ui::CAddOnTimer");
  Me.timer_update:SetUpdateScript("TOUKIBI_BUFFCOUNTER_TIMER_UPDATE_TICK");

  -- スラッシュコマンドを登録する
  local acutil = require("acutil");
  for i = 1, #SlashCommandList do
    acutil.slashCommand(SlashCommandList[i], TOUKIBI_BUFFCOUNTER_PROCESS_COMMAND);
  end

  -- フレームの表示状態を設定する
  ui.GetFrame("buffcounter"):EnableMove(Me.Settings.Movable and 1 or 0);
  Me.Show(1);
  Me.UpdatePos()
  Me.IsDragging = false;

  -- 右クリックメニューを有効にする
  frame:SetEventScript(ui.RBUTTONDOWN, 'TOUKIBI_BUFFCOUNTER_CONTEXT_MENU');

  -- タイマーを始動する
  TOUKIBI_BUFFCOUNTER_TIMER_PCCOUNT_START()
end

```