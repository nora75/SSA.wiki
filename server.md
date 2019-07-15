# サーバー起動
[ここ](https://console.cloud.google.com/home/)からgcpのコンソールに。  
SSAServerプロジェクトへのアクセス権限は学校のもので既にあるので、サーバーへブラウザからアクセス可能。  
自身で生成した公開鍵を登録する事で、windowsのユーザー名でターミナルからssh接続が可能。  

下記コマンドでサーバーの実行が可能。  
```sh
cd /home/NORA/go/src/SSAServer
./ssa-server > /home/NORA/log/ssa.log 2> /dev/null &
```
または  
```sh
/home/NORA/go/src/SSAServer/ssa-server > /home/NORA/log/ssa.log 2> /dev/null &
```
ログを見る場合。  
```sh
tail /home/NORA/log/ssa.log
```
ファイルが送られていたら。  
```sh
cat /home/NORA/go/src/SSAServer/testhoge
```
APIの仕様書は下記コマンド。  
```sh
sudo systemctl restart apache2
```
エラー等が起きて起動されてないとかはご連絡を。  