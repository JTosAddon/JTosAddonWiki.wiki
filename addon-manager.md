clone from https://github.com/Excrulon/Tree-of-Savior-Addon-Manager

# アドオンマネージャの追加の仕方

あなたのリポジトリにアドオン毎にリリースを公開する　
releaseページに移動する


![](https://github.com/JTosAddon/JTosAddonWiki/raw/master/images/createRelease.PNG)
①をクリック  　

___
![](https://github.com/JTosAddon/JTosAddonWiki/raw/master/images/releaseTag.PNG)
①と②にアドオンの名前を入力する(この名前はaddons.jsonのreleasetagに入力する)  

___
![](https://github.com/JTosAddon/JTosAddonWiki/blob/master/images/uploadfile.png)
①に暗号化したipfファイルを名前にハイフンとバージョン付けてアップロードする(このバージョンはaddons.jsonのバージョンに合わせる)  
例）experienceviewer-v1.0.0.ipf

___
[Addons/managers.json](https://github.com/JTosAddon/Addons/blob/master/managers.json) に下記の例のようにあなたのアカウント名とリポジトリ名を編集又はプルリクエストで追記する  

```json
{
	"sources" : [
		{
			"repo" : "Excrulon/Test-Addon"
		},
		{
			"repo" : "TehSeph/tos-addons"
		},
		{
			"repo" : "MizukiBelhi/ExtendedUI"
		},
		{
			"repo" : "Miei/TOS-lua"
		}
	]
}
```

その後、あなたのアドオンを管理しているリポジトリに addons.jsonを下記の例にそって作成する。
```json
[
	{
		"name" : "Experience Viewer",
		"file" : "experienceviewer",
		"extension" : "ipf",
		"fileVersion" : "v1.0.1",
		"releaseTag" : "experienceviewer",
		"unicode" : "⛄",
                "updateInfo":"v1.0.1 fixed some issue.",
		"description" : "Displays various experience values such as current experience, required experience, current percent, experience gained on last kill, kills til next level, experience per hour, and estimated time until level up.",
		"tags" : [
			"experience",
			"ui"
		]
	},
	{
		"name" : "Map Fog Viewer",
		"file" : "mapfogviewer",
		"extension" : "ipf",
		"fileVersion" : "v1.0.0",
		"releaseTag" : "mapfogviewer",
		"unicode" : "⛄",
		"description" : "Displays the fog on the map as red tiles instead of the hard to see default fog. Makes exploration really easy!",
		"tags" : [
			"map",
			"minimap",
			"fog",
			"exploration"
		]
	}
]
```

`name`: アドオンマネージャーで表示される名前。何でもいい。(日本語可だが、英語の方が望ましい)

`releaseTag`: あなたのリポジトリで管理されているリリースタグ

`fileVersion`: あなたのアドオンのバージョン。バージョンは [semantic versions](http://semver.org/) に則り記入する

`file`: あなたのIPFファイルの名前。(拡張子は除く)

`extension`: ipfと書けばよい

`unicode`: ファイル名に追加する機種依存文字。☃など

`updateInfo`: アドオンの一言更新メモ。アドオンマネージャーに表示される。(日本語可)

`description`: アドオンの詳細。アドオンマネージャーに表示される。(日本語可)

`tags`: アドオンマネージャに表示されるタグ。ui,chatなど
