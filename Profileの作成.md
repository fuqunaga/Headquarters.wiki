1. [Profileのフォルダ構成](#Profileのフォルダ構成)でフォルダをローカルPC上に作成します
1. Profileウィンドウから[[ローカルフォルダ|Profileの切り替え#ローカルフォルダ]]でそのフォルダを参照します
1. 開発中のスクリプトがリアルタイムでHQに反映されるので動作を確認します
1. GitリポジトリにPushします
1. ProfileウィンドウからGit URLで指定して自身のProfileに切り替わり正しく動作することを確認します
1. `.\HeadquartersData\profiles.json`を編集して自身のProfileを追加するとProfileウィンドウのリストに表示されるようにります


# Profileのフォルダ構成

## Scriptsフォルダを含む構成
setting.jsonは無くてもかまいません  
ほかの同梱ツールなどを含むこともできます  
```
MyProfile/
    ├── [setting.json]
    └── Scripts/
        ├── Script0.ps1
        └── Script1.ps1
```

## Scriptsフォルダのみの構成
スクリプトだけのフォルダも指定可能です  
指定したフォルダに`.ps1`ファイルが見つかるとスクリプトのみのフォルダとして参照します
```
MyScripts/
    ├── Script0.ps1
    └── Script1.ps1
```

