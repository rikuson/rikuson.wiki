# JavaScript

## ユーティリティ

### 配列から重複した値を削除

```javascript
function uniq(ary) {
  return [...new Set(ary)];
}
```

### スリープ

```javascript
await new Promise((resolve) => setTimeout(resolve, 5000));
```

## 例外処理

### Errorクラスを継承

```javascript
class SyntaxError extends Error {
}
```

### クラス名でエラー種別の判定

`err.constructor.name` からクラス名を取得することが出来るが、バンドルしたら取得される値が変わってしまう。  
そのため、下記のように記述する必要がある。

```javascript
if (err instanceof AppError) {
  console.error('Application Error!');
}
```

## Date

### UTC文字列からローカルタイムゾーンに合わせてDateオブジェクトの作成

```javascript
function createLocalDate(str) {
  const date = new Date();
  const [, year, month, day, hour, minute, second, milliseconds] = str.match(
    /(\d{4})-(\d{2})-(\d{2}) (\d{2}):(\d{2}):(\d{2}).(\d{3})/
  );
  date.setUTCFullYear(Number(year));
  date.setUTCMonth(Number(month) - 1);
  date.setUTCDate(Number(day));
  date.setUTCHours(Number(hour));
  date.setUTCMinutes(Number(minute));
  date.setUTCSeconds(Number(second));
  date.setUTCMilliseconds(Number(milliseconds));
  return date;
}
```

## History

### URLパラメーターの取得

```javascript
const url = new URL(window.location);
const val = url.searchParams.get('key');
```

### URLパラメーターの全取得

```javascript
const params = window.location.search.slice(1).split('&').reduce((acc, cur) => {
    const [key, value] = cur.split('=');
    return { ...acc, [key]: decodeURIComponent(value) };
}, {});
```

# Shell

## 検索

### 特定のディレクトリからファイル名で検索

```shell
find ./target -name '*.txt'
```

### 更新日がちょうど10日のファイルを見つける

```shell
find . -mtime 10
```

## ファイル

### ファイルが作成されたら実行

```shell
inotifywait -e CREATE -mq /your/dir --format "%f" | while read LINE; do
  echo $LINE
done
```

### BCDEdit

## Hyper-V無効化

VirtualBox を起動させたいとき、以下のコマンドを実行し Windows の再起動を行う。

```shell
$ bcdedit /set hypervisorlaunchtype off
```

## Hyper-V 有効化

Docker を起動させたいときは、以下のコマンドを実行し Windows の再起動を行う。

```shell
$ bcdedit /set hypervisorlaunchtype auto
```

### ファイルが変更されたら実行

#### Mac

```shell
fswatch your/file | while read LINE; do
  echo $LINE
done
```

### 拡張子の変換

```shell
for f in *; do
mv $f $f.txt;
done
```

## 文字列

### ランダムな文字列生成

```shell
$length=40
cat /dev/urandom | base64 | fold -w $length | head -n 1
```

### 末尾から切り取り

```shell
file=foo.mp4
echo ${file%.mp4} # foo
```

### 先頭から切り取り

```shell
file=foo.mp4
echo ${file##foo} # .mp4
```

### 置換

```shell
sed -i -e "s/before/after/g" file.txt
```

### 行末に追加

```shell
sed -i -e "$a additional" file.txt
```

### 追記

```shell
cat >> file.txt << EOB
Write something
EOB
```

### lsで一覧したファイルを操作

```shell
for file in `ls`; do
    echo "${file}"
done
```

### 日本語(マルチバイト文字)を置換する

```shell
LANG=C sed 's/[\x80-\xFF]//g' PATH

# ひらがな
sed -e 's/[ぁ-ん]//g'
sed -e 's/[\x{3041}-\x{3096}]//g'

# カタカナ
sed -e 's/[ァ-ン]//g'
sed -e 's/[\x{30A1}-\x{30FA}]//g'

# 漢字
sed -e 's/[亜-熙]//g'
sed -e 's/[々〇?\x{3400}-\x{9FFF}\x{F900}-\x{FAFF}\x{20000}-\x{2FFFF}]//g'

# 記号
sed -e 's/[　-】]//g'
sed -e 's/[\x{3001}-\x{301B}]//g'
```

### 行を検索して置換

```shell
sed -e '/TARGET/ s/GET//g'
```

### 複数のファイル内の文字列をまとめて置換

```shell
# BSD
grep -l 'SEARCH' PATH | xargs sed -i '' -e 's/SEARCH/REPLACE/g’

# Linux
grep -l 'SEARCH' PATH | xargs sed -i -e 's/SEARCH/REPLACE/g’
```

### 検索対象を挿入

```shell
sed -e 's/(string)target/¥1/'
```

## ネットワーク

### TCP疎通確認

```shell
nc -w 1 -v -z example.com 80
```

### サービスの状態確認

```shell
netstat -anp | grep :80
```

### POSTリクエスト

```shell
curl -H "Content-Type: application/json" -X POST -d "{\\"key\\": \\"value\\"}" http://example.com
```

### Webサイトを再帰的にダウンロード

```shell
wget -rkp -linf -H example.com
```

## メディア

### RTSPストリームの録画

```shell
ffmpeg -i rtsp://example.com -vcodec copy -acodec copy -f mp4 -movflags faststart output.mp4
```

### RTSPストリームの分割録画

```shell
ffmpeg -i rtsp://example.com -vcodec copy -acodec copy -f segment -segment_time 1800 -reset_timestamps 1 -segment_format_options movflags=+faststart output-%03d.mp4
```

### mp4からdurationの取得

```shell
ffprobe -i input.mp4 -show_entries format=duration -v quiet -of csv="p=0" | awk '{printf("%d\n",$1)}'
```

### mp4からサムネイルの生成

動画尺の1%の位置で画像を抽出。

```shell
duration=`ffprobe -i input.mp4 -show_entries format=duration -v quiet -of csv="p=0" | awk '{printf("%d\n",$1)}'`
ffmpeg -i input.mp4 -frames:v 1 -ss $((duration/10)) -t $duration -r 1 -f image2 output.jpg
```

### webmファイルをmp4に変換

```shell
ffmpeg -i input.webm -r 15 output.mp4
```

### HLSをダウンロード

```shell
ffmpeg -i https://example.com/video.m3u8 -c copy output.mp4
```

### mp4を圧縮

```shell
ffmpeg -i exapmle_original.mp4 -crf 35 exapmle_compressed.mp4 
```

### 一定時間でファイルを分割

```shell
ffmpeg -i input.wav -f segment -segment_time 480 -c copy output_%03d.wav
```

### トランスコード

HEVCハードウェアエンコードを利用して、高速にトランスコードを行う。

```shell
for file in /path/to/*.mp4; do ffmpeg -n -i "$file" -vf "scale=854:480" -r 29 -c:v hevc_videotoolbox -tag:v hvc1 "$(dirname "$file")/@Transcode/$(basename "${file%.mp4}").mobile480p.mp4"; done
```

## プロセス

### CPU使用率

```shell
vmstat [更新時間(秒)]
```

タイムスタンプ付き

```shell
vmstat [更新時間(秒)] -t
```

### 一覧

```shell
ps

# 全一覧
ps -A
```

```shell
top
```

### 終了

```shell
kill [PID]
```

### バックグラウンド実行

```shell
nohup [コマンド] &
```

## Docker

### Dockerfileをビルド

```shell
docker build -t <IMAGE_NAME>:<TAG> <PATH_TO_DOCKERFILE>
```

### コンテナイメージのエクスポート

```shell
docker save <IMAGE_NAME> -o archive.tar
```

### コンテナイメージのインポート

```shell
docker load -i archive.tar
```

### コンテナイメージにタグを付ける

```shell
docker tag <IMAGE_NAME>:<TAG> <IMAGE_NAME>:<NEW_TAG>
```
### コンテナ内からDockerのログに出力

Docker内のフォアグラウンドで動作しているプロセスの標準出力はDockerのログに出力される。  
バックグラウンドで動作しているプロセスの場合はリダイレクトする必要がある。

```shell
echo Hello > /proc/1/fd/1
```

### SIGTERMを送る

```shell
docker kill -s TERM <コンテナ名>
```

## Kubernetes

### Podを入れ替え

```shell
kubectl rollout restart deploy
```

## Ansible

### 特定のタスクのみを実行

目的のタスクを実行後に `Ctl-c` で強制終了。

```shell
ansible-playbook playbook.yml --step --start-at-task="ex task"
```

## openssl

### アップロード

```shell
scp index.html user@domain.com:/home/user/htdocs/
```

### ダウンロード

```shell
scp user@domain.com:/home/user/htdocs/index.html ./
```

### AES暗号化

```shell
$ echo foo | openssl aes-128-cbc -e -base64
enter aes-128-cbc encryption password: 111
Verifying - enter aes-128-cbc encryption password: 111
U2FsdGVkX19QlLCxoc1INe3O+GnzhY4qqikSxTxujGM=
```

### AES復号化

```shell
$ echo "U2FsdGVkX19QlLCxoc1INe3O+GnzhY4qqikSxTxujGM=" | openssl aes-128-cbc -d -base64
enter aes-128-cbc decryption password:
foo
```

## Node.js

### browser-sync

```shell
browser-sync start --server --files='./**'
```

### npm

リリース。

```shell
$ npm version patch # patch or minor or major
$ git tag
$ git push origin tags/v0.0.2
$ npm publish
```

## ユーティリティ

### 文字列をQRコード化

```shell
qrencode -t ansi 文字列
```

## PHP

### phpmig

最初の状態に戻す

```shell
phpmig rollback -t 0
```

### ローカルサーバー構築

```shell
php -S localhost:8080 -t public public/index.php
```

# Apache

```shell
sudo apachectl start
sudo apachectl stop
sudo apachectl restart
```

# Curl

## 標準出力

```shell
curl URL
```

## ダウンロード

```shell
curl -O URL
```

## ファイル名を指定してダウンロード

```shell
curl -o filemame URL
```

# FTP

```
ftp ftp://username:password@servername:port
ftp > cd
ftp > rmdir
ftp > delete
ftp > get
```

## ダウンロード

```
mget
```

## アップロード

```
mput
```

## 確認なしでの転送

```
prompt
```

## リネーム

```
rename
```

## 削除

```
delete
```

## ローカルディレクトリ変更

```
lcd
```

# Git

## gitignoreを作成する

```shell
gibo Python TextMate >> .gitignore
```

## ファイルを元に戻す

```shell
checkout [コミット番号] [ファイルパス]
```

## タグを設定

```shell
tag -a v1.3.11 -m 'コメント'
```

## タグをpush

```shell
push origin —-tags
push origin v1.3.11
```

# MySQL

## 接続

```shell
$ mysql -h $HOSTNAME -p -u$USERNAME $DBNAME
```

## Execute sql file

```shell
$ mysql -uroot -ppassword dbname < master.sql
```

Or

```shell
$ cat *.sql | mysql -uroot -ppassword dbname
```

## Execute sql file every second

```shell
$ while read line; do mysql -uroot -ppassword dbname -e "$line"; sleep 1; done < logs.sql
```

## Execute sql file every second from line 10

```shell
$ tail -n +10 logs.sql | while read line; do mysql -uroot -ppassword dbname -e "$line"; sleep 1; done
```

# PostgreSQL

## ODBCサーバー設定

```shell
$ sudo vim /etc/postgresql/11/main/postgresql.conf
+ listen_addresses = '*'
```

## データベースサーバー起動

```shell
$ sudo /etc/init.d/postgresql start
```

## データベース作成

PostgreSQLをインストールするとpostgresというuserが作成されています。
このuserは全ての権限を持った管理ユーザです。
インストールしただけでは、他のユーザではエラーが出てデータベースに接続できません。
そのため、はじめはpostgresユーザとしてPostgreSQLに接続する必要があります。

```shell
$ sudo -u postgres psql
postgres=# CREATE USER "takeuchi";
postgres=# CREATE DATABASE "database" WITH OWNER "postgres" ENCODING 'UTF8' LC_COLLATE = 'ja_JP.UTF-8' LC_CTYPE = 'ja_JP.UTF-8' TEMPLATE template0;
postgres=# \q
$ psql [-U takeuchi] database
$ sudo -u postgres pg_restore --dbname="database" backup.dump
$ sudo -u postgres psql database
...
```

## テーブル一覧

```shell
postgres=# \dt
```

## データベース一覧

```shell
postgres=# \l
```

## 外部SQL実行

```shell
postgres=# \i file.sql
```

## Mac

```shell
$ brew services start postgresql
postgres=# \dt;
postgres=# \q
postgres=# psql browxin
postgres=# psql -l
```

## CSVエクスポート

```shell
$ psql データベース名 -c "SQL文" -A -F, > CSVファイル名
```

# SQLite3

## 起動

```shell
$ sqlite3
```

## CSVファイルインポート

```
.separtor ,
.import foo.csv foo
.headers on
```

## CSVファイルエクスポート

```
.mode csv
.output bar.csv
```

## 画面にエクスポート

```
.output stdout
```

## SQL文実行

```
.read foo.sql
```

## INSERT文エクスポート

```
.mode insert
.output baz.sql
```

## 終了

```shell
.exit
```

## データベース一覧

```shell
.table
```

## スキーマ表示

```shell
.schema
```

# Sed

## 日本語(マルチバイト文字)を置換する

```shell
LANG=C sed 's/[\x80-\xFF]//g' PATH

# ひらがな
sed -e 's/[ぁ-ん]//g'
sed -e 's/[\x{3041}-\x{3096}]//g'

# カタカナ
sed -e 's/[ァ-ン]//g'
sed -e 's/[\x{30A1}-\x{30FA}]//g'

# 漢字
sed -e 's/[亜-熙]//g'
sed -e 's/[々〇?\x{3400}-\x{9FFF}\x{F900}-\x{FAFF}\x{20000}-\x{2FFFF}]//g'

# 記号
sed -e 's/[　-】]//g'
sed -e 's/[\x{3001}-\x{301B}]//g'
```

## 行を検索して置換

```shell
sed -e '/TARGET/ s/GET//g'
```

## 複数のファイル内の文字列をまとめて置換

```shell
# BSD
grep -l 'SEARCH' PATH | xargs sed -i '' -e 's/SEARCH/REPLACE/g'

# Linux
grep -l 'SEARCH' PATH | xargs sed -i -e 's/SEARCH/REPLACE/g'
```

## 検索対象を挿入

```shell
sed -e 's/(string)target/¥1/'
```

# Vim

## カーソル位置の単語を挿入

`C-r+C-w`

## Start vim without .vimrc

```shell
$ vim -u NONE
```

# Ansible

## Debug

```yaml
---
- name: wsl2
  hosts: wsl2
  connection: local
  gather_facts: yes
  tasks:
  - name: debug
    debug:
      msg: "{{ ansible_play_hosts }}"
```

```shell
$ ansible-playbook debug.yml -i hosts
```

### type_debug

型の確認。

```yaml
- name: debug
  debug:
    msg: "{{ 'debugging' | type_debug }}"
```

### list

キーを一覧

```yaml
dict: { name: 'Name', id: '123456789' }

- name: debug
  debug:
    msg: "{{ dict | list }}"
```

## 特定のタスクのみを実行

目的のタスクを実行後に `Ctl-c` で強制終了。

```shell
ansible-playbook playbook.yml --step --start-at-task="ex task"
```

# ffmpeg

```shell
ffmpeg -i movie.mov -vcodec copy -acodec copy out.mp4
ffmpeg -i movie.mov -vcodec libx264 -acodec copy out.mp4
```

# find

## 更新日がちょうど10日のファイルを見つける

```shell
find . -mtime 10
```

# for

## 拡張子の変換

```shell
for f in *; do
mv $f $f.txt;
done
```

## 指定回数ループ

```shell
for ((i=0; i < 10; i++)); do
    echo $i
done
```

# npm

## release

```shell
$ npm version patch # patch or minor or major
$ git tag
$ git push origin tags/v0.0.2
$ npm publish
```

## ヘルプを見る

```shell
npm help コマンド
npm --help コマンド
```

## npmのバージョンを確認する

```shell
npm -v
npm -version
npm --version
```

## package.jsonを生成する

```shell
npm init
```

## パッケージの情報を見る

```shell
npm info パッケージ名
npm view パッケージ名
npm show パッケージ名
```

## npmのリポジトリを検索する

```shell
npm search キーワード
npm s キーワード
npm se キーワード
```

## ローカルのコマンドを実行する

```shell
npx コマンド
```

## 未インストールのコマンドを実行する

```shell
npx -p パッケージ名 コマンド
```

# openssl

## AES

### 暗号化

```shell
$ echo foo | openssl aes-128-cbc -e -base64
enter aes-128-cbc encryption password: 111
Verifying - enter aes-128-cbc encryption password: 111
U2FsdGVkX19QlLCxoc1INe3O+GnzhY4qqikSxTxujGM=
```

### 復号化

```shell
$ echo "U2FsdGVkX19QlLCxoc1INe3O+GnzhY4qqikSxTxujGM=" | openssl aes-128-cbc -d -base64
enter aes-128-cbc decryption password:
foo
```

# pass

## 初期化

```shell
$ gpg --list-sercret-keys --keyid-format LONG
sec  rsa2048/XXXXXXXXX
...
$ pass init XXXXXXXXX
```

## 追加

```shell
$ pass insert archlinux.org/wiki/username
```

## パスワード生成

パスワード付きで追加することも可能。

```shell
$ pass generate archlinux.org/wiki/username
```

## 削除

```shell
$ pass rm google.com/gmail/example@gmail.com
$ pass rm -r google.com
```

## 編集

```shell
$ pass edit archlinux.org/wiki/username
```

## コピー

```shell
$ pass -c archlinux.org/wiki/username
```

## アップロード

```shell
$ pass git push -u --all
```

## 権限の修正

```shell
$ sudo chown -R $(whoami) ~/.gnupg
$ sudo find ~/.gnupg -type f -exec sudo chmod 600 {} \;
$ sudo find ~/.gnupg -type d -exec sudo chmod 700 {} \;
```

# rbenv

## Setup rbenv integration to your shell

```shell
rbenv init
```

## Check your install

```shell
curl -fsSL https://github.com/rbenv/rbenv-installer/raw/master/bin/rbenv-doctor | bash
```

## インストール済みrubyバージョン一覧

```shell
rbenv versions
```

# zip

## 圧縮

```shell
$ zip archive.zip foo.txt # foo.txtをarchive.zipに圧縮
$ zip -r archive.zip bar/ # ディレクトリを圧縮
$ zip -e archive.zip foo.txt # パスワード付き
```

## 解凍

```shell
$ unzip archive.zip
```

## 5GBを超えるファイル

```shell
$ 7z x archive.zip
```
