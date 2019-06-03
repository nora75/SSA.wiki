# 環境

## フロント

- IDE　android studio
    - バージョン 3.4以降
- 言語　kotlin
    - バージョン 1.3
- OS \-\-android7 nouget
- 共有ripo github(ここ)
- マネジメント　git 

## サーバーサイド

- golang
    - goa
- GCP

## コーディング規約

- インデント　4
- 改行コード　LF
- 文字コード　UTF-8
- コードの整形ツール(IDE備え付けで全然可)を使用する事。
- コミットメッセージ  ↑から概要、空行を1行入れて詳細を書く。日本語で書く。

## 書く画面

写真添付可能(ver1.0)  
動画は未対応。  

## 設定画面

- e-mail
- password
- ユーザ名
- GroupID作成(削除は不可)
- アカウント削除(仮)

## DB
### User
- user_num(連番)
- mail( ~50)
- password(4~ )
- user_name( ~10)
- group_id(unique)
- flag(boolean)
### Talk
- record_id(連番)
- group_id(外部)
- date
- user_name
- path_name(がんばる)
### Diary
- diary_id(連番)
- group_id(外部)
- date
- user_name
- title
- img_name
- text