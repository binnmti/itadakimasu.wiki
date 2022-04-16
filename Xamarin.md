# Posting IFormFile to webAPI from c#
- [Send image with HttpClient to POST WebApi and consume the data](https://stackoverflow.com/questions/53740665/send-image-with-httpclient-to-post-webapi-and-consume-the-data)
- [Posting IFormFile to webAPI from c#](https://stackoverflow.com/questions/69885759/posting-iformfile-to-webapi-from-c-sharp)

# MVVM
- [Capturing and updating an image source using MVVM in Xamarin](https://stackoverflow.com/questions/52836842/capturing-and-updating-an-image-source-using-mvvm-in-xamarin)

# Xamarinのサンプルがタブだったのでまずタブを作る。
- このテンプレートはテキスト切り替えであってタブ切り替えではない。
- タブの切り替え方。Android版
  - [[Java]Androidアプリでタブレイアウトを作る方法を順を追って解説](https://style.potepan.com/articles/34794.html)
  - `FragmentPagerAdapter`は古いやり方で、今は `FragmentStateAdapter`とある。
- Xamarinには`FragmentStateAdapter`はなく、`FragmentPagerAdapter`しかない。
  - `FragmentPagerAdapter`は古いやり方で、今は `FragmentStateAdapter`とある。
  - [ViewPager とフラグメント](https://docs.microsoft.com/ja-jp/xamarin/android/user-interface/controls/view-pager/viewpager-and-fragments)
  - `Android.Support.V4.App.Fragment`となっている。
- XamarinはFragmentは旧型式と怒られる。
  - 多分.net standardだから？
- [Xamarin.Android で Tabbed Layouts を使うには ~ その1](https://blog.ytabuchi.dev/entry/2017/10/29/170000)
  - ActionBar.Tab クラスは API 21 から非推奨になっていますので、ご注意ください。代替は TabLayout クラスです。（後日執筆予定）
- [Preventing Tabs from TabLayout to show in front of the app's Toolbar in Xamarin](https://stackoverflow.com/questions/58013745/preventing-tabs-from-tablayout-to-show-in-front-of-the-apps-toolbar-in-xamarin)
  - これかな。。。

# UserSecrets
[XFUserSecrets](https://github.com/ncarandini/XFUserSecrets)

# ワイヤレスデバッグ
[Android 11で追加されたワイヤレスデバッグが便利だった](https://zenn.dev/ik11235/articles/android-wireless-debug)
``` adb connect 192.168.1.123:5555 ```
# 記事
- [画像ライブラリから写真を選択する](https://docs.microsoft.com/ja-jp/xamarin/xamarin-forms/app-fundamentals/dependency-service/photo-picker)
- [Xamarin.Froms プロジェクトを .NET6 へアップグレードする](https://zenn.dev/proudust/articles/2021-12-12-xamarin-upgrade-to-dotnet6)
- [.NET standard2.x時代のMVVMライブラリ](https://qiita.com/hqf00342/items/40a753edd8e37286f996)

# HttpClientが使えない
- [Android 9(Pie)でHTTP通信を有効にする](https://qiita.com/b_a_a_d_o/items/afa0d83bbffdb5d4f6be)

# 問題点
- XAMLをVSでUI画面を見る方法が分からない。。。
- .NET6に上げるとビルドエラー。。

# 動作
- 既存プロジェクトに新規のXamarinプロジェクト登録してもエミュレータが起動しなかった。理由不明
- 完全新規で作ったら起動はした
- デスクトップはOK、ノートはandroidのロゴから動かない。。。
- デスクトップはAndroidデバイスマネージャーでPixel5ならすぐに起動。VisualStudio_android-25は起動しない。。

