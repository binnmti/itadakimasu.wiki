# ポータル
- [myページ](https://www.customvision.ai/projects/0838776c-da69-469f-8f33-8829ef5b7001#/manage)

# DBと完全に連動させるための課題
- 同じ画像の場合、同じタグなら追加しない
- 同じ画像、違うタグなら、1画像2タグの扱いになる
- ここを何とかしようとしたらプログラム側の同じ画像チェックが必要かもね。
- 後から追加された場合、前の画像がどうなるかも分からないので減ることもあるかも。再度動かした場合も結果は変わるし。まあこれはスルー

# 背景
- [交差検証](https://ja.wikipedia.org/wiki/%E4%BA%A4%E5%B7%AE%E6%A4%9C%E8%A8%BC)
- [交差検証（クロスバリデーション）とは？合わせてグリッドサーチに関しても学ぼう！](https://aiacademy.jp/media/?p=263)

# テスト認証エラー
- [Azure Custom VisionでトレーニングしたモデルをAPIで使いたい](https://qiita.com/glacefulladle/items/b91a70da1b140fd264d2)
- [Getting "Operation returned an invalid status code 'Unauthorized'" when creating a custom vision project for which I have a valid training key ](https://github.com/microsoft/Cognitive-CustomVision-Windows/issues/16)

#
まずは50枚を足してみる。そのために50枚の選別が必要。これをどこでやるか？デスクトップ上がやりやすい？エクスプローラーは遅い。ちらつく。

# 制限があるぽい
This API accepts a batch of files, and optionally tags, to create images. There is a limit of 64 images and 20 tags.
https://docs.microsoft.com/en-us/dotnet/api/microsoft.azure.cognitiveservices.vision.customvision.training.customvisiontrainingclientextensions.createimagesfromurls?view=azure-dotnet

[Custom Vision とは](https://docs.microsoft.com/ja-jp/azure/cognitive-services/custom-vision-service/overview)
> Optimization
> Custom Vision サービスは、画像間の主な違いをすばやく認識するために最適化されているため、少量のデータを含むモデルでプロトタイプの作成を始めることができます。 ラベルあたり 50 個の画像が、通常は適切な出発点です。 しかし、このサービスは、画像の微妙な違いの検出 (たとえば、品質保証のシナリオにおける小さな割れやへこみの検出) には最適ではありません。


[制限とクォータ](https://docs.microsoft.com/ja-jp/azure/cognitive-services/custom-vision-service/limits-and-quotas)
|  要素  |  F0 (free) |  S0 (standard)  |
| ---- | ---- | ---- |
|  プロジェクト  |  2	|  100  |
|  タグ/プロジェクト  |  50  |  500  |
|  プロジェクトあたりのトレーニング画像  |  5,000  |  100,000  |

ということで1タグで100個、S0 (standard)を使っても500タグまでまでしか登録は出来ない。500タグで200枚で100000枚が限界。

# customvisionさわってみる。
+ [公式](https://www.customvision.ai/)
+ [MSDN](https://docs.microsoft.com/ja-jp/azure/cognitive-services/custom-vision-service/overview)
+ [API Page](https://southcentralus.dev.cognitive.microsoft.com/docs/services/eb68250e4e954d9bae0c2650db79c653/operations/58acd3c1ef062f0344a42813)
+ [【Custom Vision 】誰でも出来る「きのこの山」と「たけのこの里」を使って画像認識 【Azure】](https://azure-recipe.kc-cloud.jp/2017/12/custom_vision_2017adcal/)
+ [クイックスタート: Custom Vision Web サイトで分類子を構築する](https://docs.microsoft.com/ja-jp/azure/cognitive-services/custom-vision-service/getting-started-build-a-classifier)
+ Microsoft.Azure.CognitiveServices.Vision.CustomVision.Training and Microsoft.Azure.CognitiveServices.Vision.CustomVision.Prediction.が消されている。。。