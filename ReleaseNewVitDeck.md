# VitDeckのリリース（開発者向け）

VitDeck自体の開発を進め、新しいバージョンをリリースしたくなった時の手順書です。

## 1.内部バージョン値の更新
VitDeck本体内で使用されているバージョン値を、機械置き換え等で次のバージョンに書き換えます。
https://github.com/VitDeck/VitDeck/commit/450ea4a9906ee15dd29e6c97acf1f688cbedad0d 等を参考にしてください。

置き換え後、その変更をコミットしてください。バージョン値を置き換えたコミットがリリースコミットになります。

## 2.パッケージのエクスポート
手順1で作成したコミットの状態で、Unity上で**Export VitDeck**を実行してください。

![image](https://github.com/user-attachments/assets/4f492c3e-b9e2-4a74-9b84-00710de73a78)

もしメニューが存在しない場合は、`Assets/VitDeck/Developer/ToolExporter`が存在し、Unityに読み込まれていることを確認してください。

![image](https://github.com/user-attachments/assets/8bf7c8b5-c0d0-4af1-affc-934707a1c82a)

エクスポートが完了すると、デスクトップに2つのUnityPackageが作成されます。

![image](https://github.com/user-attachments/assets/2d0f7ead-1fa1-497d-8767-229e693ec72c)
![image](https://github.com/user-attachments/assets/2a7b18c7-c11b-4d17-bcf6-b17b1f382538)

それぞれ、主催者(Organizer)用パッケージと出展者(Exhibitor)用パッケージとなっています。このパッケージは次の工程でGitHubにアップロードします。

## 3.リリースの作成
https://github.com/VitDeck/VitDeck/releases/new から、新しいリリースを作成します。

手順1で設定したバージョン値を使って新しいタグを設定します。

![image](https://github.com/user-attachments/assets/58f1a76f-d045-4f1f-bcfc-76c87432af88)

Generate release notesを使ってリリースノートを作成します。

![image](https://github.com/user-attachments/assets/2131a908-2aa2-4a42-9ce2-00bf45ea26b4)

次に、リリースノートの下に以下の文章を貼り付けます。URL末尾のバージョン値は手順1で設定したバージョン値に書き換えてください。

```
## インストール方法
### git URLからインストール
Package Managerの Add package from git URL... より、以下のURLを入力してインストールできます。

- `https://github.com/VitDeck/VitDeck.git?path=Packages/com.vitdeck.core#v2.0.0-exp.6`
- `https://github.com/VitDeck/VitDeck.git?path=Packages/com.vitdeck.exhibitor#v2.0.0-exp.6`
- `https://github.com/VitDeck/VitDeck.git?path=Packages/com.vitdeck.organizer#v2.0.0-exp.6`

### 埋め込みパッケージとしてインストール
以下の**Assets**より、UnityPackageをダウンロードしてUnity上ににドラッグ&ドロップしてください。
```

これでリリースノートは完成です。

次に、リリースノートの入力欄の下にある「Attach binaries by dropping them here or selecting them.」の領域をクリックしてファイルを選択し、手順2でエクスポートしたパッケージを両方アップロードしてください。

![image](https://github.com/user-attachments/assets/31cbfb64-dc69-4ec3-b0c9-524be37d088e)

最後に、必要に応じて「Set as a pre-release」にチェックを入れてから、「Publish release」をクリックしてリリースしてください。

![image](https://github.com/user-attachments/assets/2bafbf49-7ecf-42ed-8b90-a0c0ed4369da)

以上でリリースは完了です。お疲れ様でした。
