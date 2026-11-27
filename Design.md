[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、メソッドとプロパティの一覧は [[機能|API]] にあります。

## クラス

| クラス | 役割 |
|---|---|
| `IO_GIF` | GIF 全体。ヘッダとブロック列の `parse()` / `build()` / `dump()` |
| `IO_GIF_LZW` | 画像ブロックの LZW 符号のダンプ (`dumpLZWCode()`) |
| `IO_Bit` (別パッケージ) | バイト・ビット単位の読み書き |

## ヘッダと論理画面

| プロパティ | 内容 |
|---|---|
| `Signature` / `Version` | `"GIF"` / `"87a"` か `"89a"` |
| `Screen` | `['Width' => 幅, 'Height' => 高さ]` |
| `GlobalColorTableFlag` | グローバルカラーテーブルの有無 (0 か 1) |
| `ColorResolution` | 色の解像度 (ファイルの値。dump では 1 を足して表示する) |
| `SortFlag` | 色がソートされているか |
| `SizeOfGlobalColorTable` | 色数を表す値 n (色数は 2^(n+1)) |
| `BackgroundColorIndex` / `PixelAspectRatio` | 背景色の番号 / 画素の縦横比 |
| `GlobalColorTable` | `[R, G, B]` の配列の配列。無ければ `null` |
| `BlockList` | ブロックの配列 (下記) |
| `gifdata` | `parse()` に渡したデータ (16 進ダンプに使う) |

## BlockList

各要素は次のキーを持つ配列です。

| キー | 内容 |
|---|---|
| `BlockLabel` | 0x21: 拡張, 0x2C: 画像, 0x3B: 終端 (Trailer) |
| `byte_offset` / `byte_size` | ファイル中の位置と大きさ (16 進ダンプに使う) |

拡張ブロック (0x21) は、さらに次のキーを持ちます。

| キー | 内容 |
|---|---|
| `ExtensionLabel` | 0xF9: Graphic Control, 0xFF: Application, 0xFE: Comment, 0x01: Plain Text |
| `ExtensionBlockSize` | 最初のブロックの大きさ (読んだときの値) |
| `ExtensionData` | 種類ごとの値 (下表) |

| 種類 | ExtensionData のキー |
|---|---|
| Graphic Control | `Reserved` `DisposalMethod` `UserInputFlag` `TransparentColorFlag` `DelayTime` (1/100 秒) `TransparentColorIndex` |
| Application | `ApplicationIdentifier` (8 バイト) `ApplicationAuthenticationCode` (3 バイト)、サブブロックの配列 `ApplicationData` |
| Comment | 全サブブロックをつないだ `CommentData` と、各サブブロックの長さの配列 `SubBlockSizeArray` |
| Plain Text | `TextGridLeftPosition` `TextGridTopPosition` `TextGridWidth` `TextGridHeight` `CharacterCellWidth` `CharacterCellHeight` `TextForegroundColorIndex` `TextBackgroundColorIndex`、サブブロックの配列 `PlainTextData` |
| それ以外 | 最初のブロック `Data` と、サブブロックの配列 `SubBlockData` |

Graphic Control にサブブロックが付いていた場合は、それも `SubBlockData` に入ります。

画像ブロック (0x2C) は、さらに次のキーを持ちます。

| キー | 内容 |
|---|---|
| `ImageDescriptor` | `Left` `Top` `Width` `Height` `LocalColorTableFlag` `InterlaceFlag` `SortFlag` `Reserved` `SizeOfLocalColorTable` |
| `LocalColorTable` | `[R, G, B]` の配列の配列 (`LocalColorTableFlag` が 1 のときだけ) |
| `LZWMinimumCodeSize` | LZW の最小符号長 |
| `LZWcode` | 全サブブロックをつないだ LZW 符号 |
| `SubBlockSizeArray` | 各サブブロックの長さの配列 |

## parse / build の流れ

- `parse()` は、ヘッダ、論理画面、グローバルカラーテーブルをプロパティに読み、そのあとのブロックを終端 (0x3B) まで `BlockList` に積みます。
- `build()` は、プロパティと `BlockList` から GIF を作り直します。
  - カラーテーブルの大きさのフィールド (`SizeOfGlobalColorTable` など) は、配列の要素数から計算し直します。グローバルカラーテーブルの有無のフラグも配列の有無から決めます。
  - 拡張ブロックの最初のブロックは値から作り直し、大きさも計算し直します。
  - `LZWcode` は `SubBlockSizeArray` の長さで区切り直します。
  - `CommentData` は、長さが `SubBlockSizeArray` の合計と同じならその長さで、違えば 255 バイトずつに区切ります。
  - 終端 (0x3B) は最後に 1 回だけ書きます。`BlockList` に終端が無くても書かれます。
- 編集していなければ、`parse()` → `build()` で元と同じバイト列になります。

# 実装詳細

## 読み込み

- 各ファイルは、カレントディレクトリに `vendor/autoload.php` があればそれを読み、無ければ include_path から `IO/Bit.php` を読みます。
- シグネチャは確かめません。
- 0x21, 0x2C, 0x3B 以外のブロックラベルがあると、`Exception` (`Unknown Separator(...) at byte offset ...`) を投げます。`build()` も、`BlockList` に未知のラベルがあると `Exception` を投げます。
- 終端の前でデータが切れていると、IO_Bit の `IO_Bit_Exception` が出ます。

## LZW 符号のダンプ

`IO_GIF_LZW::dumpLZWCode()` は、LSB から符号を読みながら辞書を作り、1 コードごとに `[番号] 符号(読んだビット数) => [画素の位置] カラーインデックス列` を表示します。
ClearCode で辞書と符号長を初期化し、EndCode か、画素の数 (`Width × Height`) まで読むと終わります。画素の値は表示するだけで、配列としては返しません。

`dumpLZWCode_Giflib()` は giflib の解読処理を移したもので、`dump()` からは使っていません。

## 書き込み

- Graphic Control の予約ビット (`Reserved`) は 0 で書きます。
- 画像ブロックのローカルカラーテーブルの有無のフラグは、`ImageDescriptor` の `LocalColorTableFlag` をそのまま使います (大きさのフィールドだけ配列から計算します)。
- `LZWcode` が `SubBlockSizeArray` の合計より短いと、`Warning: LZWcodeLen:... < LZWcodeOffset:...` を標準エラーに出します。

# 既知の制限

- `build()` はカラーテーブルを 2 のべき乗の色数に揃えない。色数を変えたら自分で揃える必要がある (揃えないと壊れた GIF になる)。
- Graphic Control の予約ビットは 0 で書き出す。
- Plain Text の最初のブロックは、12 バイトの値だけを書き戻す (12 バイトでない場合は元に戻らない)。
- 大きさが 0 の拡張ブロックは `ExtensionData` を持たず、`build()` で Warning が出て、元と違うバイト列になる。
- `dumpLZWCode()` は、符号が ClearCode で始まることを前提にしている。
- `dump()` は最後の `BlockLabel:0x3B` のあとに改行を出さない。
- 画素のデコード・エンコードはしない (LZW 符号の表示のみ)。
