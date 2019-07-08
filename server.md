# サーバー
[ここ](https://console.cloud.google.com/home/)からgcpのコンソールに。  
SSAServerプロジェクトへのアクセス権限は学校のもので既にあるので、サーバーへブラウザからアクセス可能。  
自身で生成した公開鍵を登録する事で、windowsのユーザー名でターミナルからssh接続が可能。  

下記コマンドでサーバーの実行が可能。  
```
cd /home/NORA/go/src/SSAServer
./ssa-server &
```
または  
```
/home/NORA/go/src/SSAServer/ssa-server &
```
APIの仕様書は下記コマンド。
```
sudo systemctl restart apache2
```
エラー等が起きて起動されてないとかはご連絡を。  