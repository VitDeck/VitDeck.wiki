# アップデート通知の構成
アップデート情報を指定したURLから取得するよう構成することで、各作業者がツール自体の更新をUnity内からできるように設定できます。
更新の有無はメニューバーのVitDeck>Infoから確認できます。

![アップデート画面](https://user-images.githubusercontent.com/46106857/58798699-411c9f80-863e-11e9-9f42-5de959da57af.png)

## 更新情報JSONファイル
以下のフォーマットで最新バージョンに関する情報をJSONファイルとして作成します。VitDeckは最新のバージョンが使われていない時にバージョンアップボタンを表示します。
```
{
  "version": "1.0.0",
  "package_name": "VitDeck-1.0.0.unitypackage",
  "download_url": "https://github.com/vkettools/VitDeckTest/releases/download/1.0.0/VitDeck-1.0.0.unitypackage"
}
```

| 変数名 | 説明 |
----|---- 
| version | `Config/ProductInfo.asset`に記載されるバージョン番号。 |
| package_name | ダウンロードするunitypackageのファイル名 |
| download_url | unitypackageのダウンロード先 |

## 更新情報URLの設定
配布するツール内の[VitDeck/Assets/VitDeck/Main/JsonReleaseInfo.cs](https://github.com/vkettools/VitDeck/blob/2bac2e401e7a200804d1b8804f48525499fa600c/VitDeck/Assets/VitDeck/Main/JsonReleaseInfo.cs#L14)の`releaseUrl`にJSONファイル取得先のURLを設定してください。
```csharp
    /// <summary>
    /// 指定したURLからJSON形式のリリース情報を取得するクラス。
    /// <summary>
    public static class JsonReleaseInfo
    {
        private static string releaseUrl = "https://vkettools.github.io/VitDeckTest/releases/latest.json";
```