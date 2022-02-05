# [チュートリアル: ASP.NET Core で Web API を作成する](https://docs.microsoft.com/ja-jp/aspnet/core/tutorials/first-web-api?view=aspnetcore-6.0&tabs=visual-studio)
- Program.csが[最上位レベルのステートメント](https://docs.microsoft.com/ja-jp/dotnet/csharp/whats-new/tutorials/top-level-statements)
- [null!](https://docs.microsoft.com/ja-jp/dotnet/csharp/language-reference/operators/null-forgiving)は知らんかった。
```cs
public DbSet<TodoItem> TodoItems { get; set; } = null!;
```
# repl
- [http-repl](https://docs.microsoft.com/ja-jp/aspnet/core/web-api/http-repl/?view=aspnetcore-6.0&tabs=windows)
- [パッケージマネージャーのプロンプトからは使えない](https://stackoverflow.com/questions/63502228/httprepl-cannot-start-the-repl-when-output-is-being-redirected)

# Entitiy Framework
- [チュートリアル: パート 5 - Contoso University のサンプルに移行を適用する](https://docs.microsoft.com/ja-jp/aspnet/core/data/ef-mvc/migrations?view=aspnetcore-6.0)

- [【ASP.NET core 　RazorPageサンプル作成】EFの移行機能を使いDB作成しようとしたらエラー](https://qiita.com/gori1747/items/71d1a6024565ae506593)
    - これが結構ある。
 
.net Core
```
データベースを削除します。
dotnet tool install --global dotnet-ef
dotnet ef database drop

dotnet ef migrations add InitialCreate
dotnet ef database update
```

.net
```
enable-migrations
add-migration InitialCreate

update-database
```

- [接続文字列](https://docs.microsoft.com/ja-jp/ef/core/miscellaneous/connection-strings)

- [Razor ページのチュートリアル シリーズのパート 4。](https://docs.microsoft.com/ja-jp/aspnet/core/tutorials/razor-pages/sql?view=aspnetcore-6.0&tabs=visual-studio)
```json
"ItadakimasuContext": "Server=(localdb)\\mssqllocaldb;Database=RazorPagesMovieContext-bc;Trusted_Connection=True;MultipleActiveResultSets=true"
```
```cs
builder.Configuration.GetConnectionString("ItadakimasuContext")
```
# データベース
- [モデルを作成する](https://docs.microsoft.com/ja-jp/ef/core/modeling/)
- [チュートリアル: ASP.NET MVC アプリで EF の移行を使用して Azure にデプロイする](https://docs.microsoft.com/ja-jp/aspnet/mvc/overview/getting-started/getting-started-with-ef-using-mvc/migrations-and-deployment-with-the-entity-framework-in-an-asp-net-mvc-application)
- ↑Code First Migrations

#migrations 
-[移行の概要](https://docs.microsoft.com/ja-jp/ef/core/managing-schemas/migrations/?tabs=dotnet-core-cli)

# Post
- OK:[.NET クライアントから Web API を呼び出す (C#)](https://docs.microsoft.com/ja-jp/aspnet/web-api/overview/advanced/calling-a-web-api-from-a-net-client)
- NG:[How do I pass an object to HttpClient.PostAsync and serialize as a JSON body?
](https://stackoverflow.com/questions/36625881/how-do-i-pass-an-object-to-httpclient-postasync-and-serialize-as-a-json-body)


# ASP.NET と HttpClient
- [ASP.NET と HttpClient (CORE)](http://surferonwww.info/BlogEngine/post/2020/11/08/use-of-httpclient-in-aspnet-application.aspx)

#ルーティング
- [How can I disable some APIs of my ASP.NET application](https://www.fixes.pub/program/276529.html)
- [ASP.NET Core 5 のルーティングの基本](https://blog.beachside.dev/entry/2020/12/23/144444)
- [Swashbuckle と ASP.NET Core の概要](https://docs.microsoft.com/ja-jp/aspnet/core/tutorials/getting-started-with-swashbuckle?view=aspnetcore-6.0&tabs=visual-studio)
- [ASP.NET Core 5.0 APIのSwaggerを設定する](https://qiita.com/takanemu/items/9c7b9cb5b66dbd1181d8)

# Key Vault
- [ASP.NET Core の Azure Key Vault 構成プロバイダー](https://docs.microsoft.com/ja-jp/aspnet/core/security/key-vault-configuration?view=aspnetcore-6.0)
- [リソースにアクセスできる Azure AD アプリケーションとサービス プリンシパルをポータルで作成する](https://docs.microsoft.com/ja-jp/azure/active-directory/develop/howto-create-service-principal-portal)
- [チュートリアル:ASP.NET Core アプリで Key Vault 参照を使用する](https://docs.microsoft.com/ja-jp/azure/azure-app-configuration/use-key-vault-references-dotnet-core?tabs=core5x)
- [サービス プリンシパルを使用した認証](https://docs.microsoft.com/ja-jp/azure/quantum/optimization-authenticate-service-principal)
- [Gist - ASP.NET Core 6.0](https://gist.github.com/davidfowl/0e0372c3c1d895c3ce195ba983b1e03d)
- [ASP.NET Core アプリケーションで Azure Key Vault の使い方を改めて考えてみた](https://gooner.hateblo.jp/entry/2021/09/14/085641)