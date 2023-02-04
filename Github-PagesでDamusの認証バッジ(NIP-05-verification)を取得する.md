(Draft: 参考にしたページ)  
  
Nostr NIP-05 verification with GitHub Pages  
https://mutatrum.com/nostr-verification-through-github-pages/  
  
ブログで使っている自分のドメイン（とサーバ）で NIP-05 認証する  
https://chalow.net/2023-02-04-1.html  
  
`.well-known` ディレクトリ以下に `nostr.json` 追加  
https://github.com/huro3h/huro3h.com/blob/master/.well-known/nostr.json  
  
`_config.yml` 追加  
https://github.com/huro3h/huro3h.com/blob/master/_config.yml  
  
`https://<your-domain>/.well-known/nostr.json` にアクセスして `nostr.json` で設定した内容が返ってきたらOK  
https://huro3h.com/.well-known/nostr.json  

```json
// 20230204221049
// https://huro3h.com/.well-known/nostr.json

{
  "names": {
    "huro3h": "738ab9a53e0b80fa15b1945083ed2ca989e1f9ab9d94a5db85f1f1373e5f5389"
  }
}
```
  
(画像)  
  
<img width="300" alt="ss 1" src="https://user-images.githubusercontent.com/16791696/216769954-95fa8e43-9c02-4b30-86eb-f1ae8877d8ca.png">


