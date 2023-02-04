#### `.well-known` ディレクトリ以下に `nostr.json` 追加  
- Publick Key を hex 形式に変換する必要あり。
- https://damus.io/key/  
  
https://github.com/huro3h/huro3h.com/blob/master/.well-known/nostr.json  
  
#### `_config.yml` 追加  
https://github.com/huro3h/huro3h.com/blob/master/_config.yml  
  
#### `https://<your-domain>/.well-known/nostr.json` にアクセスして `nostr.json` で設定した内容が返ってきたらOK  
https://huro3h.com/.well-known/nostr.json  

  
#### (画像)  
  
<img width="300" alt="ss 1" src="https://user-images.githubusercontent.com/16791696/216769954-95fa8e43-9c02-4b30-86eb-f1ae8877d8ca.png">

#### (参考)  
  
Nostr NIP-05 verification with GitHub Pages  
https://mutatrum.com/nostr-verification-through-github-pages/  
  
ブログで使っている自分のドメイン（とサーバ）で NIP-05 認証する  
https://chalow.net/2023-02-04-1.html  

