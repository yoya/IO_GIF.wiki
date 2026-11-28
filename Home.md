# 紹介

IO_GIF は、GIF ファイルをブロック単位で解釈・ダンプ・再構築する PHP ライブラリです。
ヘッダ、カラーテーブル、拡張ブロック、画像ブロックを読んで値に直し、値を変えて GIF に書き戻せます。画像の LZW 符号を 1 コードずつ表示することもできます。
バイト・ビット単位の読み書きに [IO_Bit](https://github.com/yoya/IO_Bit) を使っています。

ライセンスは MIT です。

# 概要

## インストール

PHP 5.4 以降と IO_Bit (3.x か 4.x) が必要です。

```
% composer require yoya/io_gif
```

include_path に置く場合は、IO_Bit と一緒に `IO/` を置きます。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_GIF.git
% cp -r IO_Bit/IO IO_GIF/IO <PHP_INCLUDE_DIR>/.
```

## できること

- ヘッダ、論理画面、グローバルカラーテーブルを読む
- 拡張ブロック: Graphic Control (表示時間、透明色など)、Application (NETSCAPE2.0 のループなど)、Comment、Plain Text を値に直す。未知の拡張は生データのまま持つ
- 画像ブロック: 位置・大きさ・フラグ、ローカルカラーテーブル、LZW 符号を読む
- 値を変えて GIF に書き戻す。編集していなければ元と同じバイト列になる
- 構造のダンプと、LZW 符号の解読過程の表示

画素のデコードやエンコードはしません。

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_GIF/wiki/Design) | クラスの構成、プロパティと `BlockList` の形、parse / build の流れ、実装の詳細、既知の制限 |
| [利用方](https://github.com/yoya/IO_GIF/wiki/Usage) | 読む・値を変えて書き戻す・LZW 符号を表示するコード例、サンプル (gifdump.php, gifcopy.php) |
| [機能](https://github.com/yoya/IO_GIF/wiki/API) | 公開メソッドとプロパティの一覧 |
| [GIF 形式](https://github.com/yoya/IO_GIF/wiki/Format) | GIF の構造の解説 (入門から実務まで、図付き) |

# テスト

```
% php tests/run.php
```

IO_Bit は vendor/ (composer install) か include_path から読みます。composer install していなければ `php -d include_path=.:../IO_Bit tests/run.php` のようにします。失敗すると終了コード 1 を返します。
