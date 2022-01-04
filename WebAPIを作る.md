# [チュートリアル: ASP.NET Core で Web API を作成する](https://docs.microsoft.com/ja-jp/aspnet/core/tutorials/first-web-api?view=aspnetcore-6.0&tabs=visual-studio)
- Program.csが[最上位レベルのステートメント](https://docs.microsoft.com/ja-jp/dotnet/csharp/whats-new/tutorials/top-level-statements)
- [null!](https://docs.microsoft.com/ja-jp/dotnet/csharp/language-reference/operators/null-forgiving)は知らんかった。
```cs
public DbSet<TodoItem> TodoItems { get; set; } = null!;
```
# repl
- [http-repl](https://docs.microsoft.com/ja-jp/aspnet/core/web-api/http-repl/?view=aspnetcore-6.0&tabs=windows)
- [パッケージマネージャーのプロンプトからは使えない](https://stackoverflow.com/questions/63502228/httprepl-cannot-start-the-repl-when-output-is-being-redirected)

# 接続文字列
- [Razor ページのチュートリアル シリーズのパート 4。](https://docs.microsoft.com/ja-jp/aspnet/core/tutorials/razor-pages/sql?view=aspnetcore-6.0&tabs=visual-studio)
```json
"ItadakimasuContext": "Server=(localdb)\\mssqllocaldb;Database=RazorPagesMovieContext-bc;Trusted_Connection=True;MultipleActiveResultSets=true"
```
```cs
builder.Configuration.GetConnectionString("ItadakimasuContext")
```
# データベース
- [モデルを作成する](https://docs.microsoft.com/ja-jp/ef/core/modeling/)