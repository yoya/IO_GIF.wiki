[[Home]] > [[GIF 形式|Format]]

# GIF 形式

GIF ファイルの中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_GIF で読みたい人は「レベル 3」から読んでください。
IO_GIF での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | GIF を使ったことがある人 | GIF とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | ブロックの見分け方と、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | 各ブロックのフィールド、フラグのビット、LZW 符号 |
| 4. 実務 | 実際のファイルを扱う人 | アニメーション、版の違い、落とし穴、安全、道具 |

例に使う `anim.gif` は、2x2 の赤い画像と青い画像の 2 コマを、ループ・表示時間 0.5 秒・コメント `hello` 付きで ImageMagick で作った 109 バイトのファイルです。

```
% magick -delay 50 -size 2x2 xc:red \( -size 2x2 xc:blue \) -loop 0 -set comment hello anim.gif
```

# レベル 1: 入門

## GIF とは

GIF (Graphics Interchange Format) は、256 色までの画像を劣化なしに圧縮して保存する形式です。
パソコン通信の CompuServe 社が 1987 年に作り (87a)、1989 年にアニメーションや透明色に使う拡張ブロックを足しました (89a)。

- 1 枚の画像に使える色は、カラーテーブルに並べた 256 色までです。
- 1 色を透明にできます (半透明はできません)。
- 何枚もの画像を時間をずらして表示する、アニメーションに使われています。
- 圧縮には LZW を使います。LZW には Unisys 社の特許があり、そのために PNG が作られましたが、特許は 2003〜2004 年に切れました。

## 全体の形

GIF は、ファイル全体の情報 (ヘッダ、論理画面、グローバルカラーテーブル) のあとに、ブロックが並んだものです。

![GIF ファイルの全体像](https://raw.githubusercontent.com/wiki/yoya/IO_GIF/images/gif-overview.svg)

- **論理画面**は、画像を置くキャンバスの大きさです。
- **カラーテーブル**は、番号 → RGB の表です。画素は色そのものではなく、この表の番号で持ちます。全体で使うグローバルカラーテーブルと、画像ごとのローカルカラーテーブルがあります。
- **画像ブロック**は、論理画面の中のどこに、どの大きさの画像を置くかと、LZW で圧縮した画素を持ちます。
- **拡張ブロック**は、表示時間や透明色、ループ回数、コメントなどを持ちます。
- 最後は **終端** (`3B`) です。

# レベル 2: 基礎

## ブロックは先頭の 1 バイトで見分ける

| 先頭のバイト | 2 バイト目 | ブロック |
|---|---|---|
| `21` | `F9` | Graphic Control 拡張 (表示時間、透明色、消し方) |
| `21` | `FF` | Application 拡張 (NETSCAPE2.0 のループなど) |
| `21` | `FE` | Comment 拡張 |
| `21` | `01` | Plain Text 拡張 (文字を描く。ほとんど使われない) |
| `2C` | | 画像 (Image Descriptor) |
| `3B` | | 終端 (Trailer) |

`21` は `!`、`2C` は `,`、`3B` は `;` の文字です。

## サブブロック

長さの決まらないデータ (LZW 符号、コメント、Application のデータ) は、「1 バイトの長さ + その長さのデータ」を並べ、長さ 0 (`00`) で終えます。1 つのサブブロックは 255 バイトまでです。
サブブロックの長さを見れば、中身を知らないブロックも読み飛ばせます。

## 数はリトルエンディアン

2 バイトの数は、下の桁のバイトが先に来ます (リトルエンディアン)。たとえば幅の `02 00` は 2、表示時間の `32 00` は 50 です。

## 実際のバイト列

`anim.gif` を `xxd` で見ると、こうなっています。

```
00000000: 4749 4638 3961 0200 0200 f000 00ff 0000  GIF89a..........
00000010: 0000 0021 ff0b 4e45 5453 4341 5045 322e  ...!..NETSCAPE2.
00000020: 3003 0100 0000 21f9 0400 3200 0000 21fe  0.....!...2...!.
00000030: 0568 656c 6c6f 002c 0000 0000 0200 0200  .hello.,........
00000040: 0002 0284 5100 21f9 0400 3200 0000 21fe  ....Q.!...2...!.
00000050: 0568 656c 6c6f 002c 0000 0000 0200 0200  .hello.,........
00000060: 8000 00ff 0000 0002 0284 5100 3b         ..........Q.;
```

- 0〜5 バイト目: ヘッダ `GIF89a`。
- 6〜12 バイト目: 論理画面。幅 `02 00`、高さ `02 00`、フラグ `f0`、背景色 `00`、縦横比 `00`。
- 13〜18 バイト目: グローバルカラーテーブル 2 色 (`ff 00 00` 赤、`00 00 00` 黒)。
- 19 バイト目から Application 拡張: `21 ff 0b` + `NETSCAPE2.0` (11 バイト) + サブブロック `03 01 00 00` + `00`。
- 38 バイト目から Graphic Control 拡張: `21 f9 04` + `00 32 00 00` + `00`。表示時間 0x32 = 50 (0.5 秒)。
- 46 バイト目から Comment 拡張: `21 fe` + `05 hello` + `00`。
- 55 バイト目から画像: `2c` + 位置・大きさ・フラグの 9 バイト + 最小符号長 `02` + LZW のサブブロック `02 84 51` + `00`。
- 2 コマ目の画像 (87 バイト目) はフラグが `80` で、その後にローカルカラーテーブル (`00 00 ff` 青、`00 00 00` 黒) が付きます。
- 最後の `3b` が終端です。

## IO_GIF で見る

`sample/gifdump.php` は、この並びをそのまま表示します ([[利用方|Usage]])。

```
% php sample/gifdump.php -f anim.gif
Signature:GIF Version:89a
Screen: Width:2 Height:2
GlobalColorTableFlag:1 ColorResolution:8 SortFlag:0 SizeOfGlobalColorTable: 2
GlobalColorTable:
    #ff0000 #000000 
BlockLabel:0x21 ExtensionLabel:0xFF (Application Extension)
    ApplicationIdentifier:NETSCAPE ApplicationAuthenticationCode:2.0
    ApplicationData.count:1
BlockLabel:0x21 ExtensionLabel:0xF9 (Graphic Control)
    DisposalMethod:0 UserInputFlag:0
    TransparentColorFlag:0 DelayTime:50 TransparentColorIndex:0
BlockLabel:0x21 ExtensionLabel:0xFE (Comment Extension)
    CommentData:hello
BlockLabel:0x2C (Image)
    Left:0 Top:0 Width:2 Height:2
    LocalColorTableFlag:0 InterlaceFlag:0 SortFlag:0 SizeOfLocalColorTable:2
    LZWMinimumCodeSize:2
    SubBlockSizeArray:2 
    LZWcode.len:2
(以下略)
```

dump は、`ColorResolution` をファイルの値に 1 を足して、`SizeOf...ColorTable` を色数 (2^(n+1)) にして表示します。プロパティにはファイルの値 (7 と 0) が入ります。

# レベル 3: 詳細

## ヘッダと論理画面

| 位置 | 大きさ | 内容 | IO_GIF のプロパティ |
|---|---|---|---|
| 0 | 3 | `GIF` | `Signature` |
| 3 | 3 | 版 `87a` か `89a` | `Version` |
| 6 | 2 | 論理画面の幅 | `Screen['Width']` |
| 8 | 2 | 論理画面の高さ | `Screen['Height']` |
| 10 | 1 | フラグ (下の図) | `GlobalColorTableFlag` `ColorResolution` `SortFlag` `SizeOfGlobalColorTable` |
| 11 | 1 | 背景色の番号 | `BackgroundColorIndex` |
| 12 | 1 | 画素の縦横比 (0 は指定なし。それ以外は (値 + 15) / 64) | `PixelAspectRatio` |
| 13 | 3 × 色数 | グローバルカラーテーブル (フラグが 1 のときだけ) | `GlobalColorTable` |

## フラグのビット

![フラグのバイトのビット配置](https://raw.githubusercontent.com/wiki/yoya/IO_GIF/images/gif-packed.svg)

- カラーテーブルの色数は 2^(n+1) なので、2, 4, 8, ..., 256 色のどれかです。
- 色の解像度は、元の画像が 1 原色あたり何ビットだったかを表すだけで、デコードには使いません。

## 画像ブロック

| 位置 | 大きさ | 内容 | IO_GIF のキー (`ImageDescriptor` の中) |
|---|---|---|---|
| 0 | 1 | `2C` | `BlockLabel` (ブロックの側) |
| 1 | 2 | 論理画面の中での左の位置 | `Left` |
| 3 | 2 | 上の位置 | `Top` |
| 5 | 2 | 幅 | `Width` |
| 7 | 2 | 高さ | `Height` |
| 9 | 1 | フラグ (上の図) | `LocalColorTableFlag` `InterlaceFlag` `SortFlag` `Reserved` `SizeOfLocalColorTable` |
| 10 | 3 × 色数 | ローカルカラーテーブル (フラグが 1 のときだけ) | `LocalColorTable` (ブロックの側) |
| | 1 | LZW の最小符号長 | `LZWMinimumCodeSize` (ブロックの側) |
| | | LZW 符号のサブブロックの並び + `00` | `LZWcode` と `SubBlockSizeArray` (ブロックの側) |

IO_GIF は、サブブロックをつないだ LZW 符号を `LZWcode` に、各サブブロックの長さを `SubBlockSizeArray` に分けて持ちます ([[設計|Design]] の「BlockList」)。

## Graphic Control 拡張

| 位置 | 大きさ | 内容 | IO_GIF のキー (`ExtensionData` の中) |
|---|---|---|---|
| 0 | 2 | `21 F9` | `BlockLabel` / `ExtensionLabel` |
| 2 | 1 | ブロックの大きさ (4) | `ExtensionBlockSize` |
| 3 | 1 | フラグ (上の図) | `Reserved` `DisposalMethod` `UserInputFlag` `TransparentColorFlag` |
| 4 | 2 | 表示時間 (1/100 秒) | `DelayTime` |
| 6 | 1 | 透明にする色の番号 | `TransparentColorIndex` |
| 7 | 1 | `00` (終わり) | |

消し方 (Disposal Method) は、次のコマを描く前にこの画像をどうするかです。

| 値 | 意味 |
|---|---|
| 0 | 指定なし |
| 1 | そのまま残す |
| 2 | 画像の範囲を背景色に戻す |
| 3 | 画像を描く前の状態に戻す |
| 4〜7 | 未定義 |

## Application 拡張

`21 FF 0B` の後に、識別子 8 バイトと認証コード 3 バイトが続き、その後がサブブロックです。

アニメーションのループ回数は、Netscape Navigator が使い始めた `NETSCAPE2.0` で表します。GIF89a の仕様書には無く、事実上の標準です。

| サブブロック | 内容 |
|---|---|
| `03 01 LL LL` | 1 番のサブブロック。`LL LL` はループ回数 (リトルエンディアン)。0 は無限 |

`anim.gif` では `03 01 00 00` で、無限にループします。
IO_GIF はサブブロックを `ApplicationData` の配列にそのまま持ちます。中は解釈しません。

ほかに、XMP を入れる `XMP DataXMP` や、ICC プロファイルを入れる `ICCRGBG1012` などがあります。

## LZW 符号

画素 (カラーテーブルの番号) は、可変長の LZW 符号で圧縮します。

- 最小符号長を k とすると、0 〜 2^k - 1 が色の番号、2^k がクリア符号、2^k + 1 が終わりの符号で、その次から辞書に足す列の番号です。
- 符号長は k + 1 ビットから始まり、辞書が大きくなると 1 ビットずつ増えます。最大は 12 ビット (4096 個) です。
- 符号は、バイトの下位ビットから順に詰めます。

![LZW 符号の詰め方](https://raw.githubusercontent.com/wiki/yoya/IO_GIF/images/gif-lzw.svg)

IO_GIF の `gifdump.php -z` は、この解読を 1 符号ずつ表示します。

```
% php sample/gifdump.php -f anim.gif -z
(略)
    CodeBits:2 ClearCode:4 EndCode:5 LZWcodeSize:2 IndicesSize:4
    [0] 4(bits:3) => <clearCode>
    [1] 0(bits:3) => [0] 00
    [2] 6(bits:3) => [1] 00 00
    [3] 0(bits:3) => [3] 00
```

## 飛び越し (インターレース)

画像ブロックのフラグの飛び越しが 1 のとき、行は次の 4 回に分けて並びます。

| 回 | 行 |
|---|---|
| 1 | 0, 8, 16, ... (8 行ごと) |
| 2 | 4, 12, 20, ... (8 行ごと) |
| 3 | 2, 6, 10, ... (4 行ごと) |
| 4 | 1, 3, 5, ... (2 行ごと) |

# レベル 4: 実務

## アニメーションの描き方

1. 論理画面を用意します (背景の扱いはブラウザによって違い、多くは透明にします)。
2. 画像ブロックごとに、直前の Graphic Control の表示時間だけ表示し、消し方に従って次の画像を描く前の状態を作ります。
3. NETSCAPE2.0 のループ回数だけ繰り返します。

コマごとの画像は論理画面より小さくてよいので、変わった部分だけを入れて小さくできます。

## 版の違い

| 版 | 年 | 内容 |
|---|---|---|
| 87a | 1987 年 5 月 | ヘッダ、論理画面、カラーテーブル、画像ブロック、終端 |
| 89a | 1989 年 7 月 | 拡張ブロック (Graphic Control, Comment, Plain Text, Application) |

拡張ブロックを使っていれば 89a と書きます。87a と書かれた GIF にも拡張ブロックがあることがあり、多くのデコーダは版を見ずに読みます。

## よくある落とし穴

- **表示時間の下限**: 表示時間 0 や 1 (1/100 秒) は、多くのブラウザで 10 (0.1 秒) として扱われます。
- **カラーテーブルの色数**: 色数は 2 のべき乗でなければなりません。IO_GIF の `build()` は揃えないので、色数を変えたら自分で揃えます ([[設計|Design]] の「既知の制限」)。
- **背景色**: 背景色の番号を使わず、透明にするデコーダが多くあります。
- **終端の後のデータ**: `3B` の後にデータが付いていても、多くのデコーダは無視します。
- **LZW の終わり**: 終わりの符号が無かったり、画素が足りなかったりする GIF もあります。多くのデコーダは、読めたところまでを表示します。

## 安全

- **画面の大きさ**: 幅と高さは最大 65535 です。各コマの画像が論理画面からはみ出すこともあるので、メモリを取る前に確かめます。
- **LZW の辞書**: 辞書が 4096 個を超える符号、まだ無い番号 (次に足す番号より大きいもの) は壊れたデータとして扱います。
- **コマの数**: 小さなファイルに大量のコマや大きな論理画面を入れて、デコードに時間やメモリを使わせることができます。
- **サブブロック**: 長さ 0 の終わりが無いまま、ファイルが終わることがあります。

## 道具

| 道具 | 使い方 |
|---|---|
| `identify anim.gif` (ImageMagick) | コマごとの大きさと位置 |
| `magick anim.gif -coalesce frame_%d.png` | 消し方を反映した各コマを PNG にする |
| `gifsicle --info anim.gif` | ブロックの一覧、表示時間、ループ回数 |
| `xxd anim.gif` | バイト列をそのまま見る |
| `php sample/gifdump.php -f anim.gif` | IO_GIF でブロックを表示する (`-h` で 16 進ダンプ、`-z` で LZW 符号) |
| `php sample/gifcopy.php in.gif > out.gif` | IO_GIF で読んで書き直す |

## IO_GIF でどこまで読めるか

- 全ブロックを読みます。Graphic Control, Application, Comment, Plain Text は値に直し、未知の拡張はバイト列で持ちます。
- LZW 符号は表示するだけで、画素の配列にはしません。エンコードもしません。
- シグネチャは確かめません。

詳しくは [[設計|Design]] の「既知の制限」にあります。

## 255 バイト境界をまたぐ LZW 辞書

GIF の画像データには 2 種類の区切りがあります。外側のサブブロックは 1 バイトの長さが付き、最大 255 バイトです。内側の LZW 符号は可変長のビット列で、符号の途中にサブブロックの境界が来てもかまいません。デコーダは長さのバイトを取り除いてデータ部だけをつなぎ、ビット列として読みます。

テストデータの `tests/data/anim.gif` (上の例の `anim.gif` とは別のファイル) の第 1 画像は 40 × 40 画素です。生成コードは途中でクリア符号を出し、圧縮データは 255・255・69 バイトの 3 つのサブブロックに分かれます。辞書と符号長を初期化するのはクリア符号だけで、サブブロックの切り替わりではビットのバッファも辞書もそのまま引き継ぎます。LZW の終わりの符号 (End of Information) を読んだあとも、外側には長さ 0 の終端のサブブロックが残ります。

```mermaid
flowchart TD
A["長さの付いたサブブロック"] --> B["データ部だけつなぐ"]
B --> C{"LZW コード"}
C -->|Clear| D["辞書と符号長を初期化"]
C -->|通常| E["画素の番号を復号"]
C -->|EOI| F["画像の符号列が終了"]
```

[テストデータ生成コード](https://github.com/yoya/IO_GIF/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_GIF/blob/master/tests/run.php)

## 仕様

- [GRAPHICS INTERCHANGE FORMAT Version 89a](https://www.w3.org/Graphics/GIF/spec-gif89a.txt) (CompuServe, 1990 年 7 月 31 日付の文書)
- [GIF87a](https://www.w3.org/Graphics/GIF/spec-gif87.txt)
