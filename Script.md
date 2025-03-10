スクリプトを書く方向けのページです

# チュートリアルスクリプト

Profileをチュートリアルスクリプトにすることで学習用のスクリプトファイルを実行しながら確認できます

## チュートリアルスクリプトProfileへ変更

1. 右上の歯車マーク（⚙）をクリックしSettingsウィンドウを開く
1. Profile ウィンドウを開く
1. チュートリアルスクリプトの変更ボタンを押す  
   * GitHubへアクセスできる必要があります
1. 正常にProfileが切り替わると、HQ内でチュートリアル用のスクリプトが選択できるようになります
1. 順番にスクリプトを選択し、実行ボタン（▶️）横のメニューからスクリプトファイルを開き、内容とHQ上での挙動を確認します

リポジトリ上の場所  
https://github.com/fuqunaga/Headquarters/tree/main/Headquarters/Resources/TutorialScripts


# FAQ
### 日本語が文字化けする
スクリプトファイルのエンコードが**BOM付きUTF-8**になっていないかもしれません

### ヘルプが反映されない
ヘルプと関数宣言の間が２行以上空いてないかもしれません

> [スクリプト本体の最初の項目 (ヘルプの後) が関数宣言である場合は、スクリプト ヘルプの末尾と関数宣言の間に少なくとも 2 つの空白行が必要です。 それ以外の場合、ヘルプは、スクリプトのヘルプではなく、関数のヘルプとして解釈されます。](https://learn.microsoft.com/ja-jp/powershell/module/microsoft.powershell.core/about/about_comment_based_help?view=powershell-7.5#syntax-for-comment-based-help-in-scripts)

