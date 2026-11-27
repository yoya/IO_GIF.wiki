[[Home]] > [[機能|API]]

# 機能

公開メソッドとプロパティの一覧です。`BlockList` の形は [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## IO_GIF

| メソッド | 内容 |
|---|---|
| `parse($gifdata)` | GIF のデータを読む。未知のブロックラベルがあると `Exception` |
| `build()` | プロパティと `BlockList` から GIF のデータを作って返す。未知のブロックラベルがあると `Exception` |
| `dump($opts)` | 構造を表示する。`hexdump` が真なら各部分のバイト列の 16 進ダンプ、`lzwcode` が真なら LZW 符号の解読過程も出す。引数は省けない |
| `dumpColorTable($colorTable)` | カラーテーブルを `#rrggbb` で 1 行 8 色ずつ表示する |

| プロパティ | 内容 |
|---|---|
| `Signature` `Version` | ヘッダ |
| `Screen` | `Width` と `Height` の配列 |
| `GlobalColorTableFlag` `ColorResolution` `SortFlag` `SizeOfGlobalColorTable` | 論理画面のフラグ |
| `BackgroundColorIndex` `PixelAspectRatio` | 背景色の番号、画素の縦横比 |
| `GlobalColorTable` | `[R, G, B]` の配列の配列 (無ければ `null`) |
| `BlockList` | ブロックの配列 |
| `gifdata` | `parse()` に渡したデータ |
| `header_byte_size` `globalcolortable_byte_offset` `globalcolortable_byte_size` | ヘッダとグローバルカラーテーブルの位置・大きさ (16 進ダンプに使う) |

## IO_GIF_LZW

| メソッド | 内容 |
|---|---|
| `IO_GIF_LZW::dumpLZWCode($LZWcode, $codeBits, $indicesSize)` | LZW 符号を 1 コードずつ解読して表示する。`$codeBits` は `LZWMinimumCodeSize`、`$indicesSize` は画素の数 |
| `dumpLZWCode_Giflib($LZWcode, $codeBits, $LineLen)` | giflib の解読処理を移したもの (`dump()` からは使わない) |
