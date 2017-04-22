# Node.jsのインストール
Node.js公式サイト([https://nodejs.org/](https://nodejs.org/))より、Windows用のインストールパッケージをダウンロードして実行します。

▼ node.jsとnpm(パッケージマネージャ)をインストールします。デフォルトでPATHも追加されます。  
![](https://www.evernote.com/shard/s42/sh/da343440-b822-46fc-b600-00863eb94424/417c63a92bf4ad6d460047e8df8d0405/res/21d4b65d-90fa-4917-b899-8cd4e6b83dc7/写真.png?resizeSmall&width=832&alpha=)

▼PowerShellを起動して正しくインストールされていることを確認  
`node --version` => `v7.4.0`  
`npm --version` => `4.0.5`
# ソースコードをビルド
以下の手順でコマンドを実行すると、ブラウザで閲覧可能な状態にビルドできます。

▼コードを取得 (ホームディレクトリにダウンロードする場合。)  
`cd $HOME`  
`git clone https://github.com/1stop-st/frame.git`

▼ダウンロードして作成されたフォルダに移動し、ビルドを実行します。  
`cd frame`  
`npm install`  
`nom run build`
# 実行
"dist" ディレクトリに、生成されたファイルが出力されます。

▼distディレクトリをブラウザで閲覧  
`Invoke-Item dist\index.html`
***
以上です。