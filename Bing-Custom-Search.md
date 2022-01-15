# bing-custom-searchポータル
[itadakimasu](https://www.customsearch.ai/application/b51fb16d-8821-4af3-86fc-ce729d9f6c95/prod/endpoint)

# 持ち方
直接Custom Visionに上げてしまうとエラーファイルがあったりして、何枚上げるかはバラつきが出てしまう。また明らかに間違った画像があるかはCustom Visionに上げる前に判断しておきたい。この○×判定をどこでやるのがベターなのか。数百枚を一覧でみてチェックを付けて外していくみたいな処理はローカルが一番やりやすいと思う。本当はAzure Blobでやるのが良いと思うが、Blob上で一覧表示がイマイチ。また削除すると名前が抜け版になってしまう。これをどう回避するか。そこで、ツールでローカルに落として再度アップして連番を直す仕組みを作るのが良いと思う。一覧はツールでやる。削除もWindowsでやる。それをBlobに伝える。同期ツールみたいな感じか。



か、Blobに保存するか、ローカルに保存するか。全部が使えるわけではなく選別が必要。これは見ながら奴必要がある。Custom Visionでやってもいいけれど、枚数制限がばらつく。それを考えると一旦ローカル保存もなしではない？Blobを一覧で見る良いツールがないのも原因。つくってまうか？

# 使い方
- AzureポータルのBing Custom Search「概要」の「お試し下さい」。これのサンプルコードが一番役にたった。
- [クイック スタート: 初めての Bing Custom Search インスタンスを作成する](https://docs.microsoft.com/ja-jp/azure/cognitive-services/bing-custom-search/quick-start)
- [bing-custom-search](https://www.microsoft.com/en-us/bing/apis/bing-custom-search-api)
- ↑このCustom Configuration IDを使う。
- [Bingの画像検索APIを使って画像を大量に収集する](https://qiita.com/ysdyt/items/49e99416079546b65dfc)
    - [Googleの画像検索APIを使って画像を大量に収集する](https://qiita.com/ysdyt/items/02a9e6b4e70f26385abc)
- [Image Search API - v7](https://dev.cognitive.microsoft.com/docs/services/8336afba49a84475ba401758c0dbf749/operations/56b4433fcf5ff8098cef380c)

# これはもう使えない？
- [カスタム Image Search API v7 リファレンス](https://docs.microsoft.com/ja-jp/rest/api/cognitiveservices-bingsearch/bing-custom-images-api-v7-reference)
