# customvisionさわってみる。
- [クイックスタート: Custom Vision Web サイトで分類子を構築する](https://docs.microsoft.com/ja-jp/azure/cognitive-services/custom-vision-service/getting-started-build-a-classifier)
- Microsoft.Azure.CognitiveServices.Vision.CustomVision.Training and Microsoft.Azure.CognitiveServices.Vision.CustomVision.Prediction.が消されている。。。
- 先ずは手動で使ってみる。ハンバーグ10個とオムライス10個を登録。んー。これは自動化したいなり。

# 制限があるぽい
This API accepts a batch of files, and optionally tags, to create images. There is a limit of 64 images and 20 tags.
https://docs.microsoft.com/en-us/dotnet/api/microsoft.azure.cognitiveservices.vision.customvision.training.customvisiontrainingclientextensions.createimagesfromurls?view=azure-dotnet


# ポータル
- [myページ](https://www.customvision.ai/projects/0838776c-da69-469f-8f33-8829ef5b7001#/manage)