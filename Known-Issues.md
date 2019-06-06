## Known issues that will likely not be fixed
### GitHubのアクセス頻度について
githubのapiはアクセス頻度に制限があり、403エラーが発生する可能性があります。
https://developer.github.com/v3/rate_limit/
改善するには、KAMONOHASHIのユーザ情報設定画面から、GitHubのトークンを登録してください。
### apt update未実施でデプロイした際のエラー
apt update未実施でデプロイする際、nfs-commonのインストール時に`Failed to fetch ...`といったエラーが出る場合があります。
全てのマシン上で`sudo apt-get update`を実行した後、再デプロイすることで解決可能です。
