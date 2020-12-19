 - kubernetes cluster(docker-desktop、GKEなど)を用意してください。
 - [grpcの認証用のキーの作成](https://github.com/guild-utils/bot/wiki/ja:selfhosting-grpc%E3%81%AE%E8%AA%8D%E8%A8%BC%E7%94%A8%E3%81%AE%E3%82%AD%E3%83%BC%E3%81%AE%E4%BD%9C%E6%88%90)を行います
- 以下のようにリソースをデプロイしていきます
```
# grpcの認証関係(ホントはkeyとかsecret使ったほうがいい気もする)
kubectl create configmap --from-file=../client-keys
kubectl create configmap --from-file=../server-keys

# mixerをdeploy
kubectl apply -f deploy-mixer.yaml

# discordのtokenとmongodbの設定
cd kubernetes
kubectl apply -f secret.yaml
# mongodbのstorageの永続化に関する設定
kubectl apply -f storage-database.yaml
# mongodbをdeploy
kubectl apply -f deploy-database.yaml

# botをすべてまとめてdeploy
kubectl apply -f deploy-bots.yaml
```