# PG書き込み
1. 「File -> New -> Project」をクリック<br>
![1.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/195542/358d4af8-1d2d-bada-71ad-28cc6ab3d55f.png)
1. プロジェクト名を入力し「OK」をクリック (ここでは『test』)<br>
![スクリーンショット (4).png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/195542/813921bc-d729-1fbe-c682-9168448dfc02.png)
1. 作成したプロジェクトのフォルダを右クリック後、「Add New...」をクリック<br>
![スクリーンショット (5).png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/195542/270d4fe4-45d0-41f9-dc4a-5eabf2b2d68d.png)
1. 追加するRubyファイル名を指定後、「OK」をクリック　(ここでは『test.rb』)<br>
![スクリーンショット (7).png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/195542/783d4f52-a727-9dec-7470-e21a309f8bb8.png)
1. USBケーブルを使用し、ボードとPCを接続<br>
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/195542/fcee4b49-8d99-7b9e-3dc1-b0cfbe622210.png)
1. 適当なプログラムを記述後「Write」ボタンをクリック。（Start connection....）
1. ボード上のリセットスイッチを押す。(表面実装の場合「RS」,DIPの場合は「SW1」)
1. 「<font color="LightSeaGreen">The process "Write" exited normally.</font>」と表示されれば完了。<br>
![スクリーンショット (9).png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/195542/82d04005-70db-d4ad-c640-e3d7bd92665d.png)
<br>
<br>
※プログラムの書き込みが実行されない場合、他でCOMポートを使用している。(ターミナルソフト等)<br>
　または書き込み先のCOMポートが異なる場合がある(「Build and Deploy -> Writer」のportを変更)。<br>

![image](https://user-images.githubusercontent.com/24926574/79931711-96e07d00-8486-11ea-8413-b82b60aeccbd.png)