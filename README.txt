日程候補メーカー PWA版

【ファイル】
- index.html
- manifest.webmanifest
- sw.js
- icons/icon-192.png
- icons/icon-512.png

【使い方】
1. このフォルダ一式をHTTPS対応のWebサーバーへ置きます。
   例: GitHub Pages / Cloudflare Pages / Netlify / Vercel など
2. Chromeで公開URLを開きます。
3. 画面上部の「アプリをインストール」ボタン、またはChromeメニューの
   「アプリをインストール」「ホーム画面に追加」から保存します。
4. インストール後はアドレスバーなしのアプリ画面で起動できます。
5. 一度読み込めば、基本画面はオフラインでも起動できます。

注意:
index.htmlを端末から file:// で直接開いただけではService Workerを登録できないため、
正式なPWAインストールはできません。HTTPSで公開してください。
