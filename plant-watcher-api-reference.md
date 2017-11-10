```
Base URI: http://34.231.187.31:8000

植物の判定
endpoint: http://34.231.187.31:8000/get_plant
method: post
params: image
data: jpeg image
```

現状EC2インスタンス上で稼働させているが、無料枠内で使用しているとリソース不足に陥る(約5回のリクエスト)

500エラーが返ってきたら、Dockerのコンテナを再起動させる必要がある。