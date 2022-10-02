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

```bash
find ./target -name '*.txt'
```

## ファイル

### ファイルが作成されたら実行

```bash
inotifywait -e CREATE -mq /your/dir --format "%f" | while read LINE; do
  echo $LINE
done
```

### ファイルが変更されたら実行

#### Mac

```bash
fswatch your/file | while read LINE; do
  echo $LINE
done
```

## 文字列

### ランダムな文字列生成

```bash
$length=40
cat /dev/urandom | base64 | fold -w $length | head -n 1
```

### 末尾から切り取り

```bash
file=foo.mp4
echo ${file%.mp4} # foo
```

### 先頭から切り取り

```bash
file=foo.mp4
echo ${file##foo} # .mp4
```

## ネットワーク

### TCP疎通確認

```bash
nc -w 1 -v -z example.com 80
```

### サービスの状態確認

```bash
netstat -anp | grep :80
```

### POSTリクエスト

```bash
curl -H "Content-Type: application/json" -X POST -d "{\\"key\\": \\"value\\"}" http://example.com
```

## メディア

### RTSPストリームの録画

```bash
ffmpeg -i rtsp://example.com -vcodec copy -acodec copy -f mp4 -movflags faststart output.mp4
```

### RTSPストリームの分割録画

```bash
ffmpeg -i rtsp://example.com -vcodec copy -acodec copy -f segment -segment_time 1800 -reset_timestamps 1 -segment_format_options movflags=+faststart output-%03d.mp4
```

### mp4からdurationの取得

```bash
ffprobe -i input.mp4 -show_entries format=duration -v quiet -of csv="p=0" | awk '{printf("%d\n",$1)}'
```

### mp4からサムネイルの生成

動画尺の1%の位置で画像を抽出。

```bash
duration=`ffprobe -i input.mp4 -show_entries format=duration -v quiet -of csv="p=0" | awk '{printf("%d\n",$1)}'`
ffmpeg -i input.mp4 -frames:v 1 -ss $((duration/10)) -t $duration -r 1 -f image2 output.jpg
```

### webmファイルをmp4に変換

```bash
ffmpeg -i input.webm -r 15 output.mp4
```

### mp4を圧縮

```bash
ffmpeg -i exapmle_original.mp4 -crf 35 exapmle_compressed.mp4 
```

## プロセス

### CPU使用率

```bash
vmstat [更新時間(秒)]
```

タイムスタンプ付き

```bash
vmstat [更新時間(秒)] -t
```

### 一覧

```bash
ps

# 全一覧
ps -A
```

```bash
top
```

### 終了

```bash
kill [PID]
```

### バックグラウンド実行

```bash
nohup [コマンド] &
```

## Docker

### Dockerfileをビルド

```bash
docker build -t <IMAGE_NAME>:<TAG> <PATH_TO_DOCKERFILE>
```

### コンテナイメージのエクスポート

```bash
docker save <IMAGE_NAME> -o archive.tar
```

### コンテナイメージのインポート

```bash
docker load -i archive.tar
```

### コンテナイメージにタグを付ける

```bash
docker tag <IMAGE_NAME>:<TAG> <IMAGE_NAME>:<NEW_TAG>
```
### コンテナ内からDockerのログに出力

Docker内のフォアグラウンドで動作しているプロセスの標準出力はDockerのログに出力される。  
バックグラウンドで動作しているプロセスの場合はリダイレクトする必要がある。

```bash
echo Hello > /proc/1/fd/1
```

## SSH

### アップロード

```bash
scp index.html user@domain.com:/home/user/htdocs/
```

### ダウンロード

```bash
scp user@domain.com:/home/user/htdocs/index.html ./
```

## Node.js

### browser-sync

```bash
browser-sync start --server --files='./**'
```

## ユーティリティ

### 文字列をQRコード化

```bash
qrencode -t ansi 文字列
```

## PHP

### phpmig

最初の状態に戻す

```bash
phpmig rollback -t 0
```