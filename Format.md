[[Home]] > [[GIF 形式|Format]]

# GIF 形式

GIF ファイルの中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_GIF で読みたい人は「レベル 3」から読んでください。
IO_GIF での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | GIF を使ったことがある人 | GIF とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | ブロックの見分け方と、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | ブロックと拡張の種別の全一覧、各ブロックのフィールド、フラグのビット、特別な値、Application 拡張の識別子、LZW 符号 |
| 4. 実務 | 実際のファイルを扱う人 | アニメーション、版の違い、ブラウザの実装差、落とし穴、安全と CVE、道具、うんちく |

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

## ブロック種別の全一覧

GIF89a の付録 A (Quick Reference Table) にあるブロックは 10 種類です。そのうちラベルの付くものは 6 種類で、残りはファイルの決まった位置に来るラベルの無いブロックです。

![ラベルの値の空間](https://raw.githubusercontent.com/wiki/yoya/IO_GIF/images/gif-labels.svg)

| ラベル | ブロック | 分類 | 個数 | 版 | IO_GIF |
|---|---|---|---|---|---|
| なし | Header (`GIF87a` / `GIF89a`) | ラベル無し | 1 (必須) | 版の番号の対象外 | `Signature` `Version`。中身は確かめない |
| なし | Logical Screen Descriptor | ラベル無し | 1 (必須) | 87a (89a で予約ビットに意味が付いた) | 値に直す |
| なし | Global Color Table | ラベル無し | 0〜1 | 87a | `GlobalColorTable` |
| なし | Local Color Table | ラベル無し | 画像ごとに 0〜1 | 87a | `LocalColorTable` |
| `2C` (44) | Image Descriptor | 描画ブロック | 0 個以上 | 87a (89a) | 値に直す。LZW 符号はバイト列 |
| `21 01` | Plain Text Extension | 描画ブロック | 0 個以上 | 89a | 値に直す |
| `21 F9` (249) | Graphic Control Extension | 制御ブロック | 0 個以上 (描画ブロック 1 つに 1 個まで) | 89a | 値に直す |
| `21 FE` (254) | Comment Extension | 特殊用途ブロック | 0 個以上 | 89a | 文字列 (サブブロックをつないだもの) |
| `21 FF` (255) | Application Extension | 特殊用途ブロック | 0 個以上 | 89a | 識別子・認証コードと、サブブロックの配列 |
| `3B` (59) | Trailer | 特殊用途ブロック | 1 (必須) | 87a | 読んだら終わる |

拡張のラベル (`21` の次の 1 バイト) の空間は、仕様で 3 つの範囲に分けられています。

| 範囲 | 種類 | 意味 |
|---|---|---|
| `00`〜`7F` (0〜127) | 描画ブロック (Graphic Rendering) | 画面に何かを描くブロック。Trailer (`3B`) は除く。定義済みは `01` (Plain Text) |
| `80`〜`F9` (128〜249) | 制御ブロック (Control) | 次の描画ブロックの描き方を決める。定義済みは `F9` (Graphic Control) |
| `FA`〜`FF` (250〜255) | 特殊用途ブロック (Special Purpose) | 描画に関係しない。定義済みは `FE` (Comment) と `FF` (Application) |

この範囲分けは、中身を知らないブロックでも、ラベルの範囲からその効く範囲 (scope) を判断できるようにするためです。Graphic Control は、その後に来る最初の描画ブロック (画像か Plain Text) に効き、間にほかの拡張が入ってもかまいません。Comment と Application は描画に影響しません。

定義されていないラベル (上の 4 つ以外) の拡張も、ブロックの大きさとサブブロックの長さで読み飛ばせます。87a の仕様にもすでに `21` で始まる拡張ブロックの枠組みがあり、デコーダは知らない拡張を読み飛ばせなければならない、と決められていました。IO_GIF は知らないラベルの拡張を `Data` (最初のブロック) と `SubBlockData` (サブブロックの配列) に分けて持ちます。`tests/data/ext.gif` のラベル `99` の拡張は次のように表示されます。

```
BlockLabel:0x21 ExtensionLabel:0x99 (Unknown Extension)
    Data.len:3 SubBlockData.count:2
```

`21`, `2C`, `3B` 以外のバイトがブロックの先頭に来ると、IO_GIF は `Unknown Separator` の例外を投げます。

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
- 87a では、論理画面のフラグのビット 3 (89a のソート) は予約で 0、論理画面の 7 バイト目 (89a の縦横比) は 0 でした。画像ブロックのソートのビットも 89a で使い始めたものです。予約のビットは 0 で書きます。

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

### よく使われる識別子

識別子 8 バイトと認証コード 3 バイトの組で見分けます。GIF89a には登録の仕組みが無く、CompuServe の PICS フォーラムに置いた任意参加の一覧 (Courtesy Directory) で重複を避ける、と仕様の表紙にあります。

| 識別子 + 認証コード | 定義元 | 中身 |
|---|---|---|
| `NETSCAPE` + `2.0` | 事実上の標準 | サブブロック ID 1: ループ回数 (2 バイト)。ID 2: バッファリング (Firefox は読み飛ばす) |
| `ANIMEXTS` + `1.0` | 事実上の標準 | NETSCAPE2.0 と同じ形。Firefox と Wuffs は両方を同じに扱う |
| `XMP Data` + `XMP` | Adobe XMP 仕様 Part 3 | UTF-8 の XMP パケットをそのまま置き、258 バイトの「マジックトレーラ」を付ける (下) |
| `ICCRGBG1` + `012` | ICC.1:2004-10 の付録 B.6 | ICC プロファイル全体を 255 バイト以下のサブブロックに分けて入れる |

`tests/data/ext.gif` の XMP の拡張は次のように表示されます。

```
BlockLabel:0x21 ExtensionLabel:0xFF (Application Extension)
    ApplicationIdentifier:XMP Data ApplicationAuthenticationCode:XMP
    ApplicationData.count:2
```

### XMP のマジックトレーラ

XMP はサブブロックに区切らず、XMP のバイト列をそのまま置きます。UTF-8 の XMP には `00` が無いので、XMP を知らないデコーダは XMP の各バイトをサブブロックの長さと見て読み飛ばしていき、いずれ後ろのトレーラに入ります。トレーラは `01`, `FF`, `FE`, ..., `01`, `00` とブロックの終わりの `00` の 258 バイトで、どのバイトに着地しても終わりの `00` まで飛ぶように並べてある、と XMP 仕様は説明しています。

![XMP のマジックトレーラ](https://raw.githubusercontent.com/wiki/yoya/IO_GIF/images/gif-xmp-trailer.svg)

XMP 仕様は、Application 拡張は 89a で加わったものなので、87a のファイルには XMP を入れないとしています。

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

![飛び越しの 4 回の行](https://raw.githubusercontent.com/wiki/yoya/IO_GIF/images/gif-interlace.svg)

## 特別な値と決まり

| 項目 | 決まり |
|---|---|
| Trailer | `3B` 1 バイト。データストリームの終わり |
| ブロックの大きさ | 大きさのバイト自身と、後ろの終わりのサブブロックを数えない。固定長のブロックの大きさは読み飛ばしのためにあり、将来変えるためのものではない |
| Graphic Control の大きさ | 固定で 4 |
| Plain Text の大きさ | 固定で 12 |
| Application の大きさ | 固定で 11 (識別子 8 + 認証コード 3) |
| サブブロックの長さ | 0〜255。長さ 0 (`00`) が終わり (Block Terminator)。Plain Text のデータのサブブロックは 1〜255 |
| 縦横比 | 0 は情報なし。それ以外は (値 + 15) / 64 で、画素の幅 ÷ 高さ |
| 消し方 4〜7 | 未定義 (To be defined)。Firefox は 4 を 3 (前の状態に戻す) とみなし、5〜7 を 0 とみなす。4 を「前に戻す」として書くエンコーダがあるため |
| 消し方 3 の推奨 | 小さな範囲だけに使う。前の状態を保存できないデコーダは、背景色に戻してよい |
| 表示時間 0 | 仕様は 0 でないときの意味 (1/100 秒単位の待ち時間) だけを定めている。ブラウザの扱いはレベル 4 |
| ユーザー入力フラグ | 1 なら入力を待つ。表示時間もあれば、入力か時間切れの早いほう。デコーダはベル (`07`) を鳴らしてよい。表示時間なしで 1 にしないよう推奨 |
| 透明色の番号 | フラグが 1 のときだけ意味がある。その番号の画素は画面を書き換えない |
| Plain Text の文字 | `20` 未満か `F7` より大きい文字は空白として表示するよう推奨。文字セルは 8x8 か 8x16 程度を推奨 |
| LZW の最小符号長 | 通常は色のビット数。1 ビット (2 色) の画像でも 2 にする |
| LZW の符号 | クリア符号 = 2^k、終わりの符号 = 2^k + 1、辞書は 2^k + 2 から。最大 12 ビット (4095) |
| 辞書が一杯のとき (deferred clear code) | クリア符号を出さずに、12 ビットのまま辞書を変えずに符号を出し続けてよい。デコーダはクリア符号が来るまで辞書を変えない |
| 版の番号 | 使ったブロックをすべて含む、いちばん古い版を書く |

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

## ブラウザとライブラリの実装差

| 項目 | 実装 | 扱い |
|---|---|---|
| 短い表示時間 | Chromium (`deferred_image_decoder.cc`)、WebKit (`ImageDecoderCG.cpp`) | 10 ms 以下 (表示時間 0 か 1) を 100 ms にする。コメントには「広告が 0 を指定して画像を素早く点滅させる」ためで、Firefox に合わせたとある |
| 短い表示時間 | Firefox (`FrameTimeout.h`) | 0〜10 ms を 100 ms にする。コメントに、昔の IE 6 は 10〜50 ms を、Opera 7 は 10 ms を 100 ms にしていたと記録がある |
| ループ回数 | Wuffs (`decode_gif.wuffs`) | NETSCAPE2.0 の値 N (正) は「最初の再生の後に N 回繰り返す」で、全体で N + 1 回。0 は無限。拡張が無ければ 1 回 |
| ループ回数 | Firefox (`nsGIFDecoder2.cpp`) | 0 を無限ループとして扱う |
| 識別子 | Firefox, Wuffs | `NETSCAPE2.0` と `ANIMEXTS1.0` を同じに扱う |
| 消し方 4 | Firefox | 3 として扱う (レベル 3 の表) |
| LZW の最小符号長 | Firefox | 12 (MAX_LZW_BITS) を超えたらデコードを止める |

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

### 実装の有名な脆弱性

| CVE | 対象 | 中身 |
|---|---|---|
| CVE-2005-2974 | libungif 4.1.0 より前 | 細工した GIF で NULL 参照 |
| CVE-2005-3350 | libungif 4.1.0 より前 | 細工した GIF で範囲外への書き込み |
| CVE-2016-3977 | giflib 5.1.2 の gif2rgb | 背景色の番号によるヒープのバッファオーバーフロー |
| CVE-2019-15133 | GIFLIB (2019-02-16 より前) | 画像の高さが 0 だと `DGifSlurp` で 0 除算 |
| CVE-2022-28506 | GIFLIB 5.2.1 の gif2rgb | `DumpScreen2RGB()` のヒープのバッファオーバーフロー |

CVE-2016-3977 と CVE-2019-15133 は、背景色の番号がカラーテーブルの色数を超える、大きさが 0 といった「仕様では起きないはずの値」で起きています。番号はカラーテーブルの色数と、大きさは 0 でないことと論理画面と突き合わせてから使います。IO_GIF の `IO/GIF/LZW.php` の例外の名前 (`D_GIF_ERR_...`) は GIFLIB のエラーコードと同じ名前です。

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

## うんちく

- **特許**: LZW の Unisys の特許は、米国で 2003 年 6 月 20 日、欧州で 2004 年 6 月 18 日、日本で 2004 年 6 月 20 日、カナダで 2004 年 7 月 7 日に切れました (GNU の解説ページ)。LZW 自体は Welch が 1984 年の論文で発表したもので、GIF89a の付録も参考文献に挙げています。
- **サービスマーク**: GIF89a の仕様は、GIF を使うソフトの文書や画面に、GIF が CompuServe の著作物でありサービスマークであることを表示するよう求めていました。
- **端末で GIF**: GIF89a の付録 G は、通信回線越しに GIF を表示するためのエスケープシーケンスを定めています。`ESC [ > 0 g` で端末の能力を問い合わせ、`ESC [ > 1 g` で画面に、`ESC [ > 2 g` でプリンタに GIF を出します。応答の例には IBM PC の EGA の解像度 (320x200, 640x350 など) が並んでいます。
- **遅らせたクリア符号**: GIF89a の表紙は、辞書が一杯のままクリア符号を出さない「deferred clear code」に対応していないデコーダが多いので、エンコーダは少なくとも 1991 年 1 月までこの使い方をしないでほしいと頼んでいます。
- **版の日付**: 89a の仕様の文書の日付は 1990 年 7 月 31 日で、87a が 1987 年 5 月、89a が 1989 年 7 月の版と書かれています。87a の文書自体の日付は 1987 年 6 月 15 日です。

[テストデータ生成コード](https://github.com/yoya/IO_GIF/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_GIF/blob/master/tests/run.php)

## 仕様

- [GRAPHICS INTERCHANGE FORMAT Version 89a](https://www.w3.org/Graphics/GIF/spec-gif89a.txt) (CompuServe, 1990 年 7 月 31 日付の文書)
- [GIF87a](https://www.w3.org/Graphics/GIF/spec-gif87.txt) (CompuServe, 1987 年 6 月 15 日付の文書)
- [XMP Specification Part 3](https://github.com/adobe/XMP-Toolkit-SDK/blob/main/docs/XMPSpecificationPart3.pdf) (1.1.2 節 GIF)
- [ICC.1:2004-10](https://www.color.org/ICC1v42_2006-05.pdf) (付録 B.6 GIF への埋め込み)
- 実装: [Chromium deferred_image_decoder.cc](https://source.chromium.org/chromium/chromium/src/+/main:third_party/blink/renderer/platform/graphics/deferred_image_decoder.cc), [WebKit ImageDecoderCG.cpp](https://github.com/WebKit/WebKit/blob/main/Source/WebCore/platform/graphics/cg/ImageDecoderCG.cpp), [Firefox FrameTimeout.h](https://github.com/mozilla/gecko-dev/blob/master/image/FrameTimeout.h), [Firefox nsGIFDecoder2.cpp](https://github.com/mozilla/gecko-dev/blob/master/image/decoders/nsGIFDecoder2.cpp), [Wuffs decode_gif.wuffs](https://github.com/google/wuffs/blob/main/std/gif/decode_gif.wuffs)
- [GNU: GIF の特許について](https://www.gnu.org/philosophy/gif.html)
- CVE の記述: [CVE-2005-2974](https://www.cve.org/CVERecord?id=CVE-2005-2974), [CVE-2005-3350](https://www.cve.org/CVERecord?id=CVE-2005-3350), [CVE-2016-3977](https://www.cve.org/CVERecord?id=CVE-2016-3977), [CVE-2019-15133](https://www.cve.org/CVERecord?id=CVE-2019-15133), [CVE-2022-28506](https://www.cve.org/CVERecord?id=CVE-2022-28506)
