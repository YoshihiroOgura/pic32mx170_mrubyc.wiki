※このWikiは閉鎖される可能性があります。<br>
　→移植予定先https://yoshihiroogura.github.io/RBoardDocument/HOME.html
# RBoard with PIC32 & mruby/c
![mrubyc_logo_400](https://user-images.githubusercontent.com/24926574/88000650-24407580-cb39-11ea-9103-4f8c30e71b3f.png)
## はじめに
Welcome to the world of mruby/c<br>
mruby/cはCRubyやmrubyと比べ非常にコンパクトなマイコン向け言語です。

RBoardはRuby(mruby/c)をマイコンで使ってみたい！という人のための入門ボードです。<br>
できる限り低レイヤー的実装をしており様々なセンサーに対応できます。<br>

mruby/cを標準で搭載しているためMPLABX等専用IDEを使用する必要なくmruby/cIDEによる開発が可能です。<br>

また、GROVEポートを搭載しているためはんだ付け無しでも様々なセンサ・アクチュエータを使用できます。

※マルチタスクは3ファイルまで<br>
　　→最新バージョンにて複数ファイル対応済み<br>
※最新バージョンではmruby/c2.0にも対応済み<br>

各バージョンに関する情報はリリースページへ=><br>
https://github.com/YoshihiroOgura/pic32mx170_mrubyc/releases

## もくじ
* プログラム書き込み
  - [mruby/c IDEインストール](https://github.com/YoshihiroOgura/pic32mx170_mrubyc/wiki/mrubycIDEインストール)
  - [PG書き込み](https://github.com/YoshihiroOgura/pic32mx170_mrubyc/wiki/PG書き込み)
* ファームウェアアップデート
  - [アップデート手順](https://github.com/YoshihiroOgura/pic32mx170_mrubyc/wiki/アップデート手順)
* ボードの電気的仕様
  - [ピン配置等](https://github.com/YoshihiroOgura/pic32mx170_mrubyc/wiki/ピン配置等)
* RBoardにおける各クラス
  - [各クラス](https://github.com/YoshihiroOgura/pic32mx170_mrubyc/wiki/各クラス)

## サンプルプログラム
* [ADCサンプル](https://github.com/YoshihiroOgura/pic32mx170_mrubyc/wiki/ADCサンプル)
* [I2Cサンプル](https://github.com/YoshihiroOgura/pic32mx170_mrubyc/wiki/I2Cサンプル)
* [PWMサンプル](https://github.com/YoshihiroOgura/pic32mx170_mrubyc/wiki/PWMサンプル)
* [UARTサンプル](https://github.com/YoshihiroOgura/pic32mx170_mrubyc/wiki/UARTサンプル)
* [その他サンプル](https://github.com/YoshihiroOgura/pic32mx170_mrubyc/wiki/その他サンプル)

# 回路図等基板データ
**License**：CC-BY-NC-SA 3.0<br>
https://easyeda.com/YoshihiroOgura/rboard


## その他
ご質問等はIssuesにておねがいいたします。