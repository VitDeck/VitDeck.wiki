# ルールセットの作り方
VitDeckでは検証したいルールとその設定をルールセットと呼ばれる単位で管理します。ツールの管理者は独自のルールセットを作成したうえで作業者に配布することになります。ルールセットは複数作成でき、チェック時に選んで実行することができます。

## ルールセットの構成
管理者は独自のルールセットをBaseRuleSetクラスを継承して作成してください。
作成したファイルは`Assets/VitDeck/Validator/？？`に格納してください。
サンプル
```csharp
namespace VitDeck.Validator.？？
{
    /// <summary>
    /// サンプルルールセット
    /// </summary>
    public class SampleRuleSet : BaseRuleSet
    {
        public override string RuleSetName
        {
            get { return "サンプルルールセット"; }
        }
        [Validation(order = -1)]
        public IRule rule1 = new SampleRule("ルール１");
        [Validation]
        public IRule rule2 = new SampleRule2("ルール２", "カスタム設定値２");
    }
}
```
継承したクラスで以下を定義してください。
- ルールセットの名前を返す`RuleSetName`
- 各ルールを表す`IRule`フィールド
  - フィールドに検証ルールであることを表す[Validation]を付与して下さい。
  - デフォルトではルールの実行順序は不定です。
  - 事前チェックなどで順序を指定したい場合Validation属性の`order`値を指定することができます。デフォルトは0で値が小さいほど先に実行されます。

## 汎用ルールによる拡張
作成中。

## 独自ルールによる拡張
作成中。