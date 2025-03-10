ProfileとはPowerShellスクリプト群と設定をまとめたフォルダです  
Profileを切り替えることでHeadquartersを特定用途向けの状態にすることができます

Headquartersは次のフォルダ構成を想定しています

```
./HeadquartersData/
└── Profile/
    ├── setting.json
    └── Scripts/
        ├── Script0.ps1
        └── Script1.ps1
```

# Profileの切り替え
Settingsウィンドウ（右上の歯車マーク（⚙）をクリック）からProfileウィンドウを開きます  
リポジトリからダウンロードするのでgitコマンドとリポジトリへアクセスできる環境が必要です


## リストから選ぶ
あらかじめ登録されているProfileがリストから変更できます  
`.\HeadquartersData\profiles.json`にリストが記述されています

## Git URL
未登録のProfileをGitのURLを指定して切り替えできます

```
https://github.example.com/myuser/myrepository.git[?path=/path/to/subfolder][#revision]"
```
Unity Package Managerの[特定のリビジョンをターゲットにする](https://docs.unity3d.com/ja/2023.2/Manual/upm-git.html#revision)、[リポジトリのサブフォルダーにあるパッケージの指定](https://docs.unity3d.com/ja/2023.2/Manual/upm-git.html#subfolder)の書式を踏襲しています


## ローカルフォルダ
ローカルPC上の任意のフォルダをProfileとして参照できます  
シンボリックリンクとして参照するためアプリケーションをzipなどで固めて配布できない点にご注意ください  
新しいProfileの開発用途を想定しています


## バックアップ
Profileを切り替えるとそれまでのProfileは`.\HeadquartersData\ProfileBackup\Profile_[yyyyMMdd_HHmmss]`フォルダにバックアップとして残ります  
バックアップがあるとUI上に表示され復旧することも可能です


# Profileの作成

1. [Profileのフォルダ構成](#Profileのフォルダ構成)でフォルダをローカルPC上に作成します
1. Profileウィンドウから[ローカルフォルダ](#ローカルフォルダ)でそのフォルダを参照します
1. 開発中のスクリプトがリアルタイムでHQに反映されるので動作を確認します
1. GitリポジトリにPushします
1. ProfileウィンドウからGit URLで指定して自身のProfileに切り替わり正しく動作することを確認します
1. `.\Headquarters\profiles.json`を編集して自身のProfileを追加すると、Profileウィンドウのリストに表示されるようにります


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

