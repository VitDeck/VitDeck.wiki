# テンプレートの作成
以下の仕様に従って作成することで独自の入稿用テンプレートを追加することができます。

## テンプレートフォルダ構成
```
Assets
└─VitDeck
   └─Templates
     └─Sample_template (テンプレートのルートフォルダ)
       ├─SharedAssets (共有アセットを格納するフォルダ)
       └─TemplateAssets (コピーされるアセットを格納するフォルダ)
           └─RootBaseFolder
```
| フォルダ名| 説明 |
----|---- 
| Templates|自作したテンプレートを格納するフォルダ |
| Sample_template| テンプレートのルートフォルダ。名前は任意。複数のルートフォルダを追加することができる。|
| SharedAssets| テンプレートで使用されるが、コピー後の全てのシーンから共通で使用したいアセットを格納する |
| TemplateAssets| これより下のアセットが`Assets/`下にコピーされる。 |
|RootBaseFolder | コピーされるルートフォルダ。名前は任意。複数フォルダやフォルダ以外のアセットがある場合は全て`Assets/`下にコピーされる。 |

## テンプレート情報ファイル
テンプレートの名前や製作者等の情報を設定するテンプレート情報ファイル`Property.asset`をテンプレートのルートフォルダ内に作成してください。フォルダ内で右クリックし、`Create>VitDeck>Template Property`を選択することで作成でき、インスペクタで情報を編集できます
。

![Template Property](https://user-images.githubusercontent.com/46106857/58380607-05eef080-7fee-11e9-95c0-9be484729c5f.png)

| 設定項目| 説明 |
----|---- 
| Template Name|テンプレート名 |
| Description| テンプレートの説明|
| Developer| 製作者名 |
| Developer URL| 製作者のWebサイトURL |
| License | テンプレートのライセンスファイル（.txt形式でテンプレートルートフォルダ内に作成してください） |
| Replace List | テンプレート内の置換文字列設定の配列。以下の情報を指定する。 |
|  - ID | 置換情報のID（テンプレート内で一意） |
|  - Search String | 検索対象の文字列（パス内およびシーン内オブジェクト名の`{文字列}`が検索される。）|
|  - Label | 作成時の入力フィールドのラベル名。 |


## 空フォルダをテンプレートに含める
テンプレート構成に空フォルダを含める場合、そのままではunitypackageにエクスポートできないため次の方法でダミーアセットを作成してフォルダに含めてください。ダミーアセットはテンプレートのコピー時にコピーされません。

1. 空フォルダにしたいフォルダをProjectビューで選択する。
2. フォルダ内で右クリックし、`Create>VitDeck>Dummy asset`を選択する。
3. フォルダ内にDummy.assetが作成されたことを確認する。

![Dummy asset](https://user-images.githubusercontent.com/46106857/57583247-851df800-7509-11e9-8687-7d62493e2d3f.png)
## 誤操作防止ラベル
`Templates`フォルダ以下のファイルを移動・削除されたくない場合、アセットに`VitDeck.ReadOnly`ラベルを付けることで保護機能が有効になります。
このラベルはコピー時に削除されます。
保護対象のプレハブは同時にシーン内でApplyが抑止されるようになります。

![ReadOnly label](https://user-images.githubusercontent.com/46106857/57583183-ff01b180-7508-11e9-8c03-bdfdaf99a0dd.png)

## 注意点
- コピー時にテンプレート内アセットのguid参照が修正されるのはTextモードで保存したアセットのみです。
バイナリ形式のアセットが持つ参照は置換されません。 プロジェクトがForceBinaryモードだった場合、実行時に警告が出ます。
- Projectビューからアセットのインスペクタを開いた場合に表示されるApplyボタンは`VitDeck.ReadOnly`ラベルによる保護機能に対応していません。
- テンプレートに手動ベイクした場合のライティングデータ用フォルダを含めないでください。