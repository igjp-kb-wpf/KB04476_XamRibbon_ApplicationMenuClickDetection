# XamRibbon の Application Menu がクリックされたか否かを判別する方法

XamRibbon の Application Menu がクリックされたかどうかを判別するサンプルです。
`XamRibbon` の `PreviewMouseLeftButtonDown` イベントで、クリックされたオブジェクトの祖先をたどり、`ApplicationMenuPresenter` が見つかれば Application Menu のクリックと判断します。

詳しい解説は、KB 記事「[XamRibbon の Application Menu がクリックされたか否かを判別する方法](https://kb.jp.infragistics.com/?p=4476)」を参照してください。

## ポイント

- [MainWindow.xaml.cs](XamRibbonGroups/MainWindow.xaml.cs): `PreviewMouseLeftButtonDown` のハンドラーで `Utilities.GetAncestorFromType` を使って `ApplicationMenuPresenter` を探しています。コメントアウトしたコードで、Application Menu を展開しない例も示しています。
- [MainWindow.xaml](XamRibbonGroups/MainWindow.xaml): `ApplicationMenu` を持つ `XamRibbon` を配置しています。

## 実行方法

Visual Studio でソリューション `XamRibbonGroups.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework v4.5 で、Infragistics WPF 20.1 のアセンブリを参照します。これらのアセンブリは NuGet ではなく、Infragistics 製品のインストールによる参照です。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
