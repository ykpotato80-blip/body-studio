Ver.3.2 追加費用なし版
画像生成APIなし。ChatGPTへ確認用プロンプトを手動コピーし、明示的な生成指示を出すまで生成しない。画像は手動登録。
Windows: python -m http.server 8765 --bind 127.0.0.1 を展開先で実行し http://localhost:8765/ を開く。
Android: 無料枠のHTTPS静的ホスティングにアプリ本体のみ配置しChromeで開く。個人画像やバックアップを公開しない。公開は未実施。無料枠の条件は提供元で確認。
旧版でバックアップを取得してから移行する。保存領域はオリジン単位。
AIモデル初回取得は通信が必要。

GitHub Pages: 無料の公開リポジトリを作成し、index.html、sw.js、manifest.webmanifest、アイコン2枚をルートへアップロード。Settings > Pages > Deploy from a branch > main / root を選択。公開URLをAndroid Chromeで開く。公開リポジトリには個人画像やバックアップを置かない。無料条件は利用時に確認。
検証: 旧版バックアップを保存し、設定復元、画像登録、検索、比較、品質、オフライン再起動を順に確認。

チャット連携：生成タブの復元指示をコピーしChatGPTに貼り付ける。画像生成は別途明示指示する。
