# imcSound
## PlayMusic(playlistname, ???)
### *Parameter*
#### `string` *playlistname*
* プレイリスト名
* プレイリストは `playlist.xml` に記述されているものだけ指定可能

#### `number` *???*
* わからん
* 最初トラック番号かと思ったけど違った
* DirectXのPlayMusic関数と同じ引数使っても特に効果無し

### *Return*
* 成功時: `number 1`
* 失敗時: `number 0`

### *Description*
* プレイリスト内の音楽ファイルを再生する
* 同プレイリスト内に複数トラック存在する場合は、再生するたびにトラック番号を1進める
* 別のプレイリストを再生すると、今までのトラック番号も引き継ぐ
* マップのロード直後に使うと、C側の音楽再生に勝ったり負けたりして安定しない
