[[Home]] > [[利用方|Usage]]

# 利用方

メソッドとプロパティの一覧は [[機能|API]]、`BlockList` の形は [[設計|Design]] にあります。

例の `anim.gif` は、4x4 の 2 コマのアニメーション GIF (ループ指定、表示時間 0.5 秒、コメント `hello` 付き) です。

## ブロックの一覧

```php
require_once 'IO/GIF.php';

$gif = new IO_GIF();
$gif->parse(file_get_contents('anim.gif'));
echo "{$gif->Screen['Width']}x{$gif->Screen['Height']}\n";
foreach ($gif->BlockList as $block) {
    if ($block['BlockLabel'] === 0x2C) {      // Image
        $desc = $block['ImageDescriptor'];
        echo "image {$desc['Width']}x{$desc['Height']} at {$desc['Left']},{$desc['Top']}";
        echo " lzw:", strlen($block['LZWcode']), " bytes\n";
    } elseif ($block['BlockLabel'] === 0x21) { // Extension
        printf("extension 0x%02X\n", $block['ExtensionLabel']);
    }
}
```

```
4x4
extension 0xFF
extension 0xF9
extension 0xFE
image 4x4 at 0,0 lzw:4 bytes
extension 0xF9
extension 0xFE
image 4x4 at 0,0 lzw:4 bytes
```

## 値を変えて書き戻す

グローバルカラーテーブルの 1 色目、各コマの表示時間、コメントを変えます。
コメントは長さが変わると 255 バイトずつのサブブロックに区切り直されます。

```php
require_once 'IO/GIF.php';

$gif = new IO_GIF();
$gif->parse(file_get_contents('anim.gif'));
$gif->GlobalColorTable[0] = [0x00, 0x80, 0x00];  // 1 色目を緑に
foreach ($gif->BlockList as $idx => $block) {
    if ($block['BlockLabel'] !== 0x21) {
        continue;
    }
    switch ($block['ExtensionLabel']) {
    case 0xF9:  // Graphic Control
        $gif->BlockList[$idx]['ExtensionData']['DelayTime'] = 100;  // 1 秒
        break;
    case 0xFE:  // Comment
        $gif->BlockList[$idx]['ExtensionData']['CommentData'] = str_repeat('x', 300);
        break;
    }
}
file_put_contents('output.gif', $gif->build());
```

書き戻した GIF を読み直すと、コメントの `SubBlockSizeArray` は `[255, 45]` になります。
カラーテーブルの色数を変えるときは、2 のべき乗 (2, 4, ..., 256) に揃えてください ([[設計|Design]] の「既知の制限」)。

## LZW 符号を表示する

```php
foreach ($gif->BlockList as $block) {
    if ($block['BlockLabel'] === 0x2C) {
        $desc = $block['ImageDescriptor'];
        IO_GIF_LZW::dumpLZWCode($block['LZWcode'], $block['LZWMinimumCodeSize'],
                                $desc['Width'] * $desc['Height']);
        break;
    }
}
```

```
    CodeBits:2 ClearCode:4 EndCode:5 LZWcodeSize:4 IndicesSize:16
    [0] 4(bits:3) => <clearCode>
    [1] 0(bits:3) => [0] 00
    [2] 6(bits:3) => [1] 00 00
    [3] 7(bits:3) => [3] 00 00 00
    [4] 8(bits:4) => [6] 00 00 00 00
    [5] 9(bits:4) => [10] 00 00 00 00 00
    [6] 0(bits:4) => [15] 00
```

`[番号] 符号(読んだビット数) => [画素の位置] カラーインデックス列` の形です。`dump(['lzwcode' => true])` (`gifdump.php -z`) でも同じものが出ます。

## サンプル

`sample/` に 2 つのスクリプトがあります。composer で入れた場合は `vendor/yoya/io_gif/sample/` にあります。

| スクリプト | 使い方 | 内容 |
|---|---|---|
| `gifdump.php` | `-f <gif> [-h] [-z]` | 構造を表示する。`-h` で各部分のバイト列の 16 進ダンプ、`-z` で LZW 符号の解読過程を加える |
| `gifcopy.php` | `<gif>` | parse して build し直した GIF を標準出力に出す |

どちらも、解釈できないブロックがあるとメッセージを標準エラーに出して終了コード 1 で終わります。

```
% php sample/gifdump.php -f anim.gif
Signature:GIF Version:89a
Screen: Width:4 Height:4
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
    Left:0 Top:0 Width:4 Height:4
    LocalColorTableFlag:0 InterlaceFlag:0 SortFlag:0 SizeOfLocalColorTable:2
    LZWMinimumCodeSize:2
    SubBlockSizeArray:4 
    LZWcode.len:4
(omit)
BlockLabel:0x3B
% php sample/gifcopy.php anim.gif > copy.gif   # 元と同じバイト列になる
```
