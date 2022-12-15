Welcome to the resize_for_simutrans wiki!

このアプリは、Simutransのアドオン用の画像を効率的に拡大・縮小してくれるアプリです。

# ダウンロード・インストール・起動方法

本プログラムをzip等としてダウンロード・解凍してください。

本プログラム内に resize_for_simutra
ns.tar.gz または resize_for_simutrans.7z ファイルがあります。こちらを解凍すると、複数のファイルが展開されますので、その中から実行ファイル resize_for_simutrans.exe を探し起動してください。

# 使用方法
![wiki_1](https://user-images.githubusercontent.com/118958719/207828836-4d2dfbbb-044e-48d2-8c07-bdfd4421ba14.png)

アプリケーションを起動すると、このような画面が表示されます。

![wiki_2](https://user-images.githubusercontent.com/118958719/207828712-dac66a55-598d-4abe-bcb6-9f295647d4fd.png)

まず、「ファイルを選択」の「選択」を押して画像ファイルを選んでください。

![wiki_3](https://user-images.githubusercontent.com/118958719/207828714-3c2a968e-f05a-42e6-a67d-49fd6d2c74f7.png)

次に、元の画像のpakサイズと、拡大縮小後の生成する画像のpakサイズを入力してください。

![wiki_4](https://user-images.githubusercontent.com/118958719/207828717-2a7d5872-1e85-4bb2-9d63-3c35510cc4a0.png)

変換処理方法として、2種類提供しています (2022年12月15日現在)。くっきりを選択すると鮮明な画像になりますが、不自然な点が生じる可能性があります。ぼんやりを選択すると、多少画像がぼやけますが色が比較的連続的になります。

![wiki_5](https://user-images.githubusercontent.com/118958719/207828718-1ff167ad-62fb-4d42-843c-7fe207688027.png)

変換を実行を押してください。ポップアップで画像選択画面が表示されますので、出力する画像名を入力しokを押してください。

![wiki_6](https://user-images.githubusercontent.com/118958719/207828720-ca28493b-cefb-4d95-bbd4-aa160a2e8cf3.png)

数秒立つと、画像が生成されます。成功した場合、このように表示されます。

![wiki_7](https://user-images.githubusercontent.com/118958719/207828722-2efc8c49-74d8-45c4-a318-eb87eac153ff.png)

元画像のpakサイズが不正確な場合など、エラーが発生した場合はこのように表示されます。

# トラブルシューティング

1. 変換を実行を押しても反応しない

- 未入力の項がある可能性があります。

2. 「画像がありません」とエラーが表示される

- 選択された画像名が正しいか確認してください。

3. 「画像サイズが正しくありません」とエラーが表示される

- 元画像のpakサイズは正しいですか? また、元の画像はpakサイズの整数倍の大きさですか? 異なる場合にこのエラーが出ます。