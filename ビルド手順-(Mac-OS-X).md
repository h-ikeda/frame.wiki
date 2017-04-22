# Node.jsのインストール
Node.js公式サイト([https://nodejs.org/](https://nodejs.org/))より、Mac用のインストールパッケージをダウンロードして実行します。
→ node.jsとnpm(パッケージマネージャ)がインストールされます。

▼ターミナルを起動して正しくインストールされていることを確認  
`node --version` => `v6.9.4`  
`npm --version` => `3.10.10`
# ビルドと実行
以下の手順でコマンドを実行すると、ブラウザで閲覧可能な状態にビルドできます。

▼コードを取得 (ホームディレクトリにダウンロードする場合。"~"はホームディレクトリの意味。)  
`cd ~`  
`git clone https://github.com/1stop-st/frame.git`

▼ダウンロードして作成されたフォルダに移動し、ビルドを実行します。  
`cd frame`  
`npm install`  
`nom run build`

"dist" ディレクトリに、生成されたファイルが出力されます。

▼destディレクトリをブラウザで閲覧  
`open dist/index.html`

以上です。