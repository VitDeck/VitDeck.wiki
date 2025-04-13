# 言語設定の拡張
VitDeckでは日本語以外を母国語とするユーザーに対しても同一のワークフローを提供することを目的に、翻訳機能を搭載しています。

## 基本的な使い方
VitDeckをインストールすると、 `Assets\VitDeck\Config` フォルダが生成され、その中に `LanguageSettings` アセットが生成されます。

LanguageSettingsはシンプルな設定ファイルで、VitDeck内にインストールされている言語を表示し、その切り替えをサポートしています。

![image](https://github.com/user-attachments/assets/7897fed9-8a34-4dc1-ad51-0d4107ffcedf)

# カスタマイズ（開発者向け）
`LocalizedMessage` クラスのAPIを利用することで、翻訳機能をカスタマイズすることができます。

## 翻訳の追加
拡張ルールへの対応、他の言語への対応、もしくは既存のテキストの上書きをしたい場合は、`LocalizedMessage.AddDictionary()` 関数を呼び出してください。

```c#
[InitializeOnLoadMethod] // これらの設定はUnityのReload Domainで揮発するため、InitializeOnLoadで毎回呼び出してください。
private static void Initialize()
{
    LocalizedMessage.AddDictionary(SystemLanguage.Japanese, jpDictionary); // 日本語用辞書の追加登録
    LocalizedMessage.AddDictionary(SystemLanguage.English, enDictionary); // 英語用辞書の追加登録
    LocalizedMessage.AddDictionary(SystemLanguage.Chinese, cnDictionary); // 中国語用辞書の追加登録（LanguageSettingsでも中国語が選べるようになります）
}
```

## 言語の上書き固定
外部ツール側で言語設定を管理したい場合は、`LocalizedMessage.CurrentLanguage` に設定したい言語を直接設定してください。
```c#
[InitializeOnLoadMethod] // これらの設定はUnityのReload Domainで揮発するため、InitializeOnLoadで毎回呼び出してください。
private static void Initialize()
{
    // 外部から言語を設定した場合、Assets/VitDeck/Config/LanguageSettings.assetは無視されるようになります。
    LocalizedMessage.CurrentLanguage = SystemLanguage.Japanese; 
}
```