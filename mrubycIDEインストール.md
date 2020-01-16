# IDEインストール
1. [mruby/c IDE](https://www.s-itoc.jp/activity/research/mrubyc/mrubyc_download/)をダウンロード後、解凍
1. [mrubyコンパイラ1.4（ZIP：1.5MB）](https://www.s-itoc.jp/activity/research/mrubyc/mrubyc_download/)をダウンロード後、解凍
1. mruby/c IDEの解凍したフォルダのmrubyc_ide.exeを起動
1. 上部タブの「File -> Settings...」をクリック<br>
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/195542/bbf4a521-6254-bb97-98ee-9ded21d28cbe.png)<br>
1. 「Build and Deploy -> Cmpiler」の「mrbc」項目にmrubyコンパイラ1.4を解凍したフォルダ内にある「mrbc.exe」のpathを指定<br>
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/195542/ae9435e3-cb8d-7523-0e81-9d570d34eb6b.png)<br>
1. 「Build and Deploy -> Writer」の「mrbwrite」項目にmruby/c IDEを解凍したフォルダ内にある「mrbwrite.exe」のpathを指定
1. 「Build and Deploy -> Writer」の「Options」項目に「-s 19200」と書き込み、「Apply」、「OK」をクリック<br>
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/195542/265319b6-b071-03f4-2647-22c9e93bc958.png)<br>