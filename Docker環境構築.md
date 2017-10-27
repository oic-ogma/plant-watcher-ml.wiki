Dockerfileのあるディレクトリ下で

`docker build -t {任意のイメージ名} .`

`docker run --name {任意のコンテナ名} -v {プロジェクトの絶対パス}:/home -d -p 8000:8000 {作成したイメージ名} python home/ml/model_api.py`

例) `docker run --name pw -v $(pwd):/home -d -p 8000:8000 plant-watcher python home/ml/model_api.py`