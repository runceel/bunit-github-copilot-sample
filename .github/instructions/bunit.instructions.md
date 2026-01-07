---
description: bUnit を使用した Blazor コンポーネントのユニットテスト実装ガイド
applyTo: '**/*.razor,**/*Tests.cs,**/*Test.cs'
---

# bUnit - Blazor コンポーネントテストライブラリガイド

このドキュメントは、bUnit を使用した Blazor コンポーネントのユニットテスト実装に関する包括的なガイドです。

## 概要

**bUnit** は Blazor コンポーネント専用のテストライブラリであり、包括的で安定したユニットテストを簡単に記述できるよう設計されています。

### 主要な特徴

- C# または Razor 構文を使用してコンポーネントをセットアップおよび定義
- セマンティック HTML 比較を使用した結果の検証
- コンポーネントの操作、検査、イベントハンドラのトリガー
- パラメータ、カスケーディング値、サービスの注入
- IJSRuntime、Blazor 認証・認可などのモック
- ミリ秒単位で実行される高速なテスト（ブラウザベースの UI テストは通常数秒かかる）
- xUnit、NUnit、MSTest、TUnit などのテストフレームワークに対応

### バージョン互換性

| bUnit バージョン | .NET バージョン |
|------------------|-----------------|
| 1.x | .NET Core 3.1 ~ .NET 9 |
| 2.x | .NET 8 以降（.NET 9 推奨） |

**推奨バージョン**: 2.3.4 以降  
**対象 .NET バージョン**: .NET 9.0 以降  
**互換性**: .NET 8.0 でも動作しますが、.NET 9.0 の最新機能を活用するには .NET 9.0 を推奨

## セットアップとインストール

### NuGet パッケージのインストール

```powershell
# メインの bUnit パッケージ（推奨）
dotnet add package bUnit

# または個別にインストール
dotnet add package bUnit.core
dotnet add package bUnit.web

# .NET 9 で必要な追加パッケージ
dotnet add package Microsoft.NET.Test.Sdk
```

### テストプロジェクトの作成

```powershell
# bUnit テンプレートをインストール（初回のみ）
dotnet new install bunit.template

# .NET 9 用の xUnit ベースの bUnit テストプロジェクトを作成
dotnet new bunit --framework xunit -o MyBlazorApp.Tests

# または他のフレームワークを指定
# dotnet new bunit --framework nunit -o MyBlazorApp.Tests
# dotnet new bunit --framework mstest -o MyBlazorApp.Tests
# dotnet new bunit --framework xunitv3 -o MyBlazorApp.Tests

# プロジェクトファイルで .NET 9 をターゲットに設定
# <TargetFramework>net9.0</TargetFramework>
```

### 追加パッケージ（オプション）

```powershell
# ソースコード生成器（セットアップコードを最小化）
dotnet add package bUnit.generators

# Testing Library の query API 実装
dotnet add package bUnit.web.query

# Verify との統合
dotnet add package Verify.Bunit

# FluentAssertions 拡張
dotnet add package FluentAssertions.BUnit
```

### .NET 9 プロジェクト設定

手動でプロジェクトを作成する場合、`.csproj` ファイルは以下のようになります：

```xml
<Project Sdk="Microsoft.NET.Sdk.Razor">

  <PropertyGroup>
    <TargetFramework>net9.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <IsPackable>false</IsPackable>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="bunit" Version="2.3.4" />
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.12.0" />
    <PackageReference Include="xunit" Version="2.9.4" />
    <PackageReference Include="xunit.runner.visualstudio" Version="3.0.1">
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
      <PrivateAssets>all</PrivateAssets>
    </PackageReference>
    <PackageReference Include="coverlet.collector" Version="6.0.4" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\YourBlazorProject\YourBlazorProject.csproj" />
  </ItemGroup>

</Project>
```

## .NET 9 での注意点と新機能

### .NET 9 の変更点

1. **ImplicitUsings の有効化**: .NET 9 では `ImplicitUsings` がデフォルトで有効になっており、一般的な using ディレクティブが自動的にインポートされます
2. **Nullable 参照型**: `Nullable` が有効になっており、null 許容性の警告に注意が必要です
3. **パフォーマンス向上**: .NET 9 のランタイムパフォーマンス改善により、テスト実行速度がさらに向上しています
4. **新しい Blazor 機能**: .NET 9 の新しい Blazor 機能（ストリーミングレンダリング、強化されたフォーム処理など）のテストにも対応

### .NET 9 でのテストプロジェクト構成

```csharp
// _Imports.razor または GlobalUsings.cs
global using Bunit;
global using Xunit;
global using Microsoft.AspNetCore.Components;
global using Microsoft.AspNetCore.Components.Web;
global using Microsoft.Extensions.DependencyInjection;
```

## テストアプローチの選択

### ユニットテスト vs E2E テスト

| 項目 | ユニットテスト | E2E テスト |
|------|---------------|-----------|
| テストスコープ | Razor コンポーネント (Razor/C#) のみ | Razor コンポーネント + CSS/JS |
| 実行時間 | ミリ秒 | 数秒 |
| コンポーネントインスタンスへのアクセス | 可能 | 不可能 |
| 環境への依存性 | なし | あり |
| 信頼性 | より高い | より低い |

### シナリオ別の推奨アプローチ

| シナリオ | 推奨アプローチ | 備考 |
|---------|--------------|-----|
| JS インタラクションなしのコンポーネント | ユニットテスト | JS や DOM API へのアクセスが不要な場合、ユニットテストに不利な点はない |
| シンプルな JS インタラクションを持つコンポーネント | ユニットテスト | IJSRuntime インターフェースを通じて JS 対話を簡単にモック可能 |
| 複雑な JS コードに依存するコンポーネント | ユニットテスト + 個別の JS テスト | コンポーネントと JS を別々にテスト |
| JS による DOM 操作に依存するコンポーネント | E2E テスト | JS と Blazor コードを一緒に検証 |
| モックが困難なサードパーティライブラリに依存 | E2E テスト | E2E テストが唯一のオプションの場合がある |

## 基本的なテストパターン

### パターン 1: C# クラスでのテスト (.NET 9)

```csharp
using Bunit;
using Xunit;

namespace MyBlazorApp.Tests;

// .NET 9 では ImplicitUsings により多くの using が不要
public class CounterTests : BunitContext
{
    [Fact]
    public void CounterShouldIncrementWhenClicked()
    {
        // Arrange: コンポーネントをレンダリング
        var cut = Render<Counter>();
        var paraElm = cut.Find("p");

        // Act: ボタンをクリックしてカウンターをインクリメント
        cut.Find("button").Click();

        // Assert: 結果を検証
        var paraElmText = paraElm.TextContent;
        paraElmText.MarkupMatches("Current count: 1");
    }
}
```

### パターン 2: Razor 構文でのテスト

```razor
@using Bunit
@inherits BunitContext
@code {
    [Fact]
    public void CounterShouldIncrementWhenClicked()
    {
        // Arrange: コンポーネントをレンダリング
        var cut = Render(@<Counter />);
        
        // Act: ボタンをクリック
        cut.Find("button").Click();
        
        // Assert: マークアップを検証
        cut.Find("p").MarkupMatches(@<p>Current count: 1</p>);
    }
}
```

### パターン 3: BunitContext を明示的にインスタンス化

基底クラスから継承できない場合は、各テストで `BunitContext` をインスタンス化できます：

```csharp
public class CounterTests
{
    [Fact]
    public void CounterShouldIncrementWhenClicked()
    {
        // Arrange: BunitContext をインスタンス化
        using var ctx = new BunitContext();
        var cut = ctx.Render<Counter>();
        
        // Act: ボタンをクリック
        cut.Find("button").Click();
        
        // Assert: 結果を検証
        cut.Find("p").MarkupMatches("<p>Current count: 1</p>");
    }
}
```

## 高度なテストテクニック

### パラメータの渡し方

```csharp
public class MyComponentTests : BunitContext
{
    [Fact]
    public void ComponentWithParameters()
    {
        // パラメータを渡してコンポーネントをレンダリング
        var cut = Render<MyComponent>(parameters => parameters
            .Add(p => p.Title, "Test Title")
            .Add(p => p.Count, 10)
            .Add(p => p.IsEnabled, true)
        );
        
        // 検証
        Assert.Contains("Test Title", cut.Markup);
    }
}
```

### カスケーディングパラメータの設定

```csharp
public class ChildComponentTests : BunitContext
{
    [Fact]
    public void ComponentWithCascadingParameters()
    {
        // カスケーディング値を提供
        var cut = Render<ChildComponent>(parameters => parameters
            .Add(p => p.CascadingParam, new MyData { Value = "Test" })
        );
        
        // 検証
        Assert.Contains("Test", cut.Markup);
    }
}
```

### 依存性注入のモック

```csharp
public class ServiceInjectionTests : BunitContext
{
    [Fact]
    public void ComponentWithInjectedService()
    {
        // モックサービスを登録
        var mockService = new Mock<IMyService>();
        mockService.Setup(s => s.GetData()).Returns("Mocked Data");
        Services.AddSingleton(mockService.Object);
        
        // コンポーネントをレンダリング
        var cut = Render<MyComponent>();
        
        // 検証
        Assert.Contains("Mocked Data", cut.Markup);
        mockService.Verify(s => s.GetData(), Times.Once);
    }
}
```

### IJSRuntime のモック

```csharp
public class JSInteropTests : BunitContext
{
    [Fact]
    public void ComponentWithJSInterop()
    {
        // IJSRuntime をモック
        var jsRuntimeMock = JSInterop.SetupVoid("console.log");
        
        // コンポーネントをレンダリング
        var cut = Render<ComponentWithJS>();
        
        // JS 呼び出しを検証
        jsRuntimeMock.VerifyInvoke("console.log");
    }
}
```

### 非同期操作のテスト (.NET 9)

```csharp
public class AsyncComponentTests : BunitContext
{
    [Fact]
    public async Task ComponentWithAsyncOperation()
    {
        // Arrange
        var cut = Render<AsyncComponent>();
        
        // Assert: 初期状態を検証
        Assert.Contains("Loading...", cut.Markup);
        
        // Act: 非同期操作の完了を待つ（.NET 9 の改善されたタスク処理）
        cut.WaitForState(() => !cut.Markup.Contains("Loading..."), 
            timeout: TimeSpan.FromSeconds(5));
        
        // Assert: 最終状態を検証
        Assert.Contains("Data loaded", cut.Markup);
    }
    
    [Fact]
    public async Task ComponentWithModernAsyncPattern()
    {
        // .NET 9 の新しい非同期パターンに対応
        var cut = Render<ModernAsyncComponent>();
        
        // WaitForAssertion を使用した非同期検証
        await cut.WaitForAssertionAsync(() => 
        {
            Assert.Contains("Data loaded", cut.Markup);
        }, timeout: TimeSpan.FromSeconds(5));
    }
}
```

### イベントハンドラのテスト

```csharp
public class FormComponentTests : BunitContext
{
    [Fact]
    public void ComponentEventHandlers()
    {
        var cut = Render<FormComponent>();
        
        // 入力フィールドに値を設定
        var input = cut.Find("input");
        input.Change("New Value");
        
        // フォームを送信
        var form = cut.Find("form");
        form.Submit();
        
        // 結果を検証
        Assert.Contains("Form submitted with: New Value", cut.Markup);
    }
}
```

### ライフサイクルメソッドのテスト

```csharp
public class LifecycleTests : BunitContext
{
    [Fact]
    public void ComponentLifecycle()
    {
        var mockService = new Mock<ILifecycleService>();
        Services.AddSingleton(mockService.Object);
        
        // コンポーネントをレンダリング（OnInitialized が呼ばれる）
        var cut = Render<LifecycleComponent>();
        
        // OnInitialized での呼び出しを検証
        mockService.Verify(s => s.Initialize(), Times.Once);
        
        // パラメータを変更（OnParametersSet が呼ばれる）
        cut.SetParametersAndRender(parameters => parameters
            .Add(p => p.Value, "New Value")
        );
        
        // OnParametersSet での呼び出しを検証
        mockService.Verify(s => s.OnParametersChanged(), Times.Once);
    }
}
```

## セマンティック HTML 比較

### MarkupMatches の使用

`MarkupMatches` は通常の文字列比較とは異なり、HTML のセマンティクスを理解します：

```csharp
public class SemanticComparisonTests : BunitContext
{
    [Fact]
    public void SemanticHTMLComparison()
    {
        var cut = Render<MyComponent>();
        
        // これらは同じとみなされる（空白の違いは無視される）
        cut.Find("div").MarkupMatches("<div>  <p>Text</p>  </div>");
        cut.Find("div").MarkupMatches("<div><p>Text</p></div>");
        
        // 属性の順序も無視される
        cut.Find("button").MarkupMatches("<button class=\"btn\" id=\"submit\">Submit</button>");
        cut.Find("button").MarkupMatches("<button id=\"submit\" class=\"btn\">Submit</button>");
    }
}
```

### カスタム比較オプション

```csharp
public class CustomComparisonTests : BunitContext
{
    [Fact]
    public void CustomComparisonOptions()
    {
        var cut = Render<MyComponent>();
        
        // 特定の属性を無視
        cut.Find("div").MarkupMatches("<div>Content</div>", 
            options => options.IgnoreAttribute("data-timestamp"));
    }
}
```

## 認証・認可のテスト

### AuthorizeView のテスト

```csharp
public class AuthorizationTests : BunitContext
{
    [Fact]
    public void ComponentWithAuthorization()
    {
        // 認証状態を設定
        var authContext = this.AddTestAuthorization();
        authContext.SetAuthorized("TestUser");
        authContext.SetRoles("Admin");
        authContext.SetClaims(new Claim("Department", "IT"));
        
        // コンポーネントをレンダリング
        var cut = Render<AuthorizedComponent>();
        
        // 認証されたコンテンツが表示されることを検証
        Assert.Contains("Welcome, TestUser", cut.Markup);
    }

    [Fact]
    public void ComponentWithoutAuthorization()
    {
        // 未認証状態を設定
        this.AddTestAuthorization();
        
        // コンポーネントをレンダリング
        var cut = Render<AuthorizedComponent>();
        
        // 未認証メッセージが表示されることを検証
        Assert.Contains("Please log in", cut.Markup);
    }
}
```

## ベストプラクティス

### 1. BunitContext の適切な破棄

```csharp
// BunitContext を継承する場合（推奨）
public class MyComponentTests : BunitContext
{
    [Fact]
    public void Test1()
    {
        var cut = Render<MyComponent>();
        // テスト実行...
    }
    // テストクラスが破棄される際に自動的にクリーンアップされる
}

// または、明示的にインスタンス化する場合
public class MyComponentExplicitTests
{
    [Fact]
    public void ProperBunitContextDisposal()
    {
        using var ctx = new BunitContext();
        var cut = ctx.Render<MyComponent>();
        // テスト実行...
    } // using ブロック終了時に自動的に破棄される
}
```

### 2. 再利用可能なテストフィクスチャ

```csharp
public class ComponentTestFixture : IDisposable
{
    public BunitContext Context { get; private set; }
    
    public ComponentTestFixture()
    {
        Context = new BunitContext();
        // 共通のサービス設定
        Context.Services.AddSingleton<IMyService, MockMyService>();
    }
    
    public void Dispose()
    {
        Context?.Dispose();
    }
}

public class MyComponentTests : IClassFixture<ComponentTestFixture>
{
    private readonly ComponentTestFixture _fixture;
    
    public MyComponentTests(ComponentTestFixture fixture)
    {
        _fixture = fixture;
    }
    
    [Fact]
    public void Test1()
    {
        var cut = _fixture.Context.Render<MyComponent>();
        // テスト実行...
    }
}
```

### 3. 効率的な要素検索

```csharp
public class ElementFindingTests : BunitContext
{
    [Fact]
    public void EfficientElementFinding()
    {
        var cut = Render<MyComponent>();
        
        // CSS セレクタを使用
        var button = cut.Find("button.primary");
        var input = cut.Find("#username");
        var items = cut.FindAll("li.item");
        
        // 要素が見つからない場合は例外がスローされる
        // 要素の存在を確認する場合は
        var element = cut.FindComponents<ChildComponent>().FirstOrDefault();
        Assert.NotNull(element);
    }
}
```

### 4. WaitFor メソッドの使用

```csharp
public class WaitForTests : BunitContext
{
    [Fact]
    public void WaitForStateChange()
    {
        var cut = Render<AsyncComponent>();
        
        // 非同期データの読み込みを待つ
        cut.WaitForState(() => cut.Find("div.data").TextContent != "Loading...");
        
        // タイムアウトを指定
        cut.WaitForState(
            () => cut.Find("div.status").TextContent == "Complete",
            timeout: TimeSpan.FromSeconds(5)
        );
        
        // 要素が表示されるまで待つ
        cut.WaitForElement("button.submit");
    }
}
```

### 5. エラーハンドリングのテスト

```csharp
public class ErrorHandlingTests : BunitContext
{
    [Fact]
    public void ComponentErrorHandling()
    {
        // エラーをスローするサービスをモック
        var mockService = new Mock<IDataService>();
        mockService.Setup(s => s.GetData())
            .Throws(new InvalidOperationException("Service error"));
        Services.AddSingleton(mockService.Object);
        
        // コンポーネントをレンダリング
        var cut = Render<ErrorHandlingComponent>();
        
        // エラーメッセージが表示されることを検証
        Assert.Contains("An error occurred", cut.Markup);
    }
}
```

### 6. コンポーネント階層のテスト

```csharp
public class ComponentHierarchyTests : BunitContext
{
    [Fact]
    public void ComponentHierarchy()
    {
        var cut = Render<ParentComponent>();
        
        // 子コンポーネントを検索
        var childComponents = cut.FindComponents<ChildComponent>();
        Assert.Equal(3, childComponents.Count);
        
        // 特定の子コンポーネントと対話
        var firstChild = childComponents[0];
        firstChild.Find("button").Click();
        
        // 親コンポーネントの状態変更を検証
        Assert.Contains("Child clicked", cut.Markup);
    }
}
```

## パフォーマンス最適化

### 1. 大量のコンポーネントインスタンスを避ける

コンポーネントインスタンスごとにオーバーヘッドが発生します（約 0.06 ms/インスタンス）。
数千のコンポーネントをレンダリングする必要がある場合は、子コンポーネントを親に統合することを検討してください。

### 2. RenderFragment の活用

```csharp
// 子コンポーネントの代わりに RenderFragment を使用
@code {
    private RenderFragment<ChatMessage> ChatMessageDisplay = message =>
        @<div class="chat-message">
            <span class="author">@message.Author</span>
            <span class="text">@message.Text</span>
        </div>;
}
```

### 3. 過剰なパラメータ受け渡しを避ける

パラメータが多すぎる場合は、カスタムクラスにまとめることを検討してください。

## トラブルシューティング

### よくある問題と解決策

#### 1. 要素が見つからない

```csharp
// 問題: 要素が非同期でレンダリングされる
// 解決策: WaitForElement を使用
var button = cut.WaitForElement("button.submit", timeout: TimeSpan.FromSeconds(5));
```

#### 2. 状態の変更が反映されない

```csharp
// 問題: StateHasChanged が自動的に呼ばれない
// 解決策: 明示的にレンダリングをトリガー
cut.Render();
```

#### 3. JS インタラクションのモックが機能しない

```csharp
// 問題: JS 呼び出しの戻り値が設定されていない
// 解決策: Setup で戻り値を指定
ctx.JSInterop.Setup<string>("getLocalStorage", "key").SetResult("value");
```

## テストフレームワークとの統合

### xUnit との使用

```csharp
using Xunit;
using Bunit;

public class MyTests
{
    [Fact]
    public void TestWithXUnit() { }
    
    [Theory]
    [InlineData(1)]
    [InlineData(2)]
    public void ParameterizedTest(int value) { }
}
```

### NUnit との使用

```csharp
using NUnit.Framework;
using Bunit;

[TestFixture]
public class MyTests
{
    [Test]
    public void TestWithNUnit() { }
    
    [TestCase(1)]
    [TestCase(2)]
    public void ParameterizedTest(int value) { }
}
```

### MSTest との使用

```csharp
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Bunit;

[TestClass]
public class MyTests
{
    [TestMethod]
    public void TestWithMSTest() { }
    
    [DataTestMethod]
    [DataRow(1)]
    [DataRow(2)]
    public void ParameterizedTest(int value) { }
}
```

## 参考リソース

### 公式ドキュメント

- **bUnit 公式サイト**: https://bunit.dev
- **GitHub リポジトリ**: https://github.com/bUnit-dev/bUnit
- **Microsoft Learn - Blazor テスト**: https://learn.microsoft.com/aspnet/core/blazor/test

### 関連パッケージ

- **Verify.Bunit**: スナップショットテスト用
- **FluentAssertions.BUnit**: より読みやすいアサーション
- **bunit.web.query**: Testing Library スタイルの query API

### コミュニティリソース

- bUnit は MudBlazor など多くの人気 Blazor ライブラリで使用されています
- 活発なコミュニティとコントリビューターが存在

## まとめ

bUnit は Blazor コンポーネントの包括的なユニットテストを可能にする強力なライブラリです。
このガイドラインに従うことで、保守性が高く、安定したテストスイートを構築できます。

### キーポイント

1. **適切なテストアプローチの選択**: ユニットテスト vs E2E テスト
2. **TestContext の適切な管理**: using パターンの使用
3. **セマンティック HTML 比較の活用**: MarkupMatches の使用
4. **モックとDIの効果的な使用**: サービスと依存性の適切なモック
5. **非同期操作の適切な処理**: WaitFor メソッドの使用
6. **パフォーマンスの考慮**: 大量のコンポーネントインスタンスを避ける

---

**最終更新**: 2026年1月  
**bUnit バージョン**: 2.3.4 以降  
**対象 .NET バージョン**: .NET 9.0 以降  
**互換性**: .NET 8.0 以降でも動作

### .NET 9 移行時の注意事項

1. **プロジェクトファイルの更新**: `<TargetFramework>net9.0</TargetFramework>` に設定
2. **NuGet パッケージの更新**: すべてのパッケージを .NET 9 互換バージョンに更新
3. **Nullable 参照型**: .NET 9 では null 許容性の警告がより厳密になっています
4. **ImplicitUsings**: 多くの using ディレクティブが自動的にインポートされます
5. **パフォーマンス**: .NET 9 のランタイム改善により、テストがより高速に実行されます

### .NET 9 の新機能への対応

- **ストリーミングレンダリング**: `StreamingRenderingComponent` のテストには `WaitForState` を活用
- **強化されたフォーム**: 新しいフォーム機能のテストには追加のアサーションが必要な場合があります
- **パフォーマンス最適化**: .NET 9 の最適化により、大規模なコンポーネントツリーのテストが高速化

### リファレンス

- [.NET 9 の新機能](https://learn.microsoft.com/dotnet/core/whats-new/dotnet-9)
- [Blazor in .NET 9](https://learn.microsoft.com/aspnet/core/blazor/what-is-blazor)
- [bUnit 公式サイト](https://bunit.dev)
