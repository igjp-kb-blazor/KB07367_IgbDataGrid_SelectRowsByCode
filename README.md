# IgbDataGrid – コードで行を選択する。

IgbDataGrid の行を、コードで選択・選択解除するサンプルです。
行選択を有効にした上で、`SelectAllRows` メソッドで全行を選択し、`SelectedKeys` に `IgbPrimaryKeyValue` を追加または削除して特定の行を選択・解除します。

詳しい解説は、KB 記事「[IgbDataGrid – コードで行を選択する。](https://kb.jp.infragistics.com/?p=7367)」を参照してください。

## ポイント

- [Index.razor](KB7367_SampleApp1/Pages/Index.razor): 複数行選択を有効にした `IgbDataGrid` と 4 つのボタンを置いています。ボタンのクリックで、`SelectAllRows`、`SelectedKeys.Add`、`SelectedKeys` の要素の削除、`DeselectAllRows` を呼び、コードで行を選択・解除します。

## 実行方法

Visual Studio でソリューション `KB7367_SampleApp1.sln` を開いて実行してください。
ターゲットフレームワークは net5.0 で、NuGet パッケージ `IgniteUI.Blazor` 21.2.22 を使います。`IgbDataGrid` は非推奨のコントロールのため、記事の作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
