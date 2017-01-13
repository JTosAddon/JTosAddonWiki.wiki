# 執筆途中

# DeveloperConsoleとは？
アドオンです。  
アドオンマネージャーにあり、開発効率がぐーんと上がるので、開発される方は是非導入してください。  

# どうするの？
基本的には、↓のアドオンチュートリアル(英語)の通りです。  
https://github.com/Tree-of-Savior-Addon-Community/Addon-Tutorial  

ToSの仕様として、ipf内で使用しているluaとxmlが「(ToSインストールフォルダ)\data\addon_d\(アドオン名)」のフォルダ内にあると、そちらが優先されます。  
ですので、luaを直接書き換えて、dofileコマンド(luaのコマンド。ファイル読み込み)で読み込み直すことにより、luaの変更が即反映されます。  
これを利用して、開発を進めていきます。  

1. 適当なluaファイル、xmlファイルを用意し、ipfファイルを作成する  
   ここでは例として、上記アドオンチュートリアルのページにある「helloaddon.lua」「helloaddon.xml」「📖helloaddon.ipf」を使用します。
2. (ToSインストールフォルダ)\data フォルダに「addon_d」フォルダを作る  
3. 上記で作成した「addon_d」フォルダ内に、「(ipfファイル名のフォルダ)」を作成し、その中に 1. で用意したluaファイルとxmlファイルを入れる  
   halloaddon.ipfの例で言うと、この段階でのフォルダツリー構成は以下のようになります。  
   (ToSインストールフォルダ)  
      ├data  
      │　└addon_d  
      │　　　└halloaddon  
      │　　　　　├helloaddon.lua  
      │　　　　　└helloaddon.xml  
      └📖helloaddon.ipf  
4.  ToSを起動させる  
    この時点で、ipfより「(ToSインストールフォルダ)\data\addon_d\(アドオン名)」内のファイルが優先して読み込まれます。  
