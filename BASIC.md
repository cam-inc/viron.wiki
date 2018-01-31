## How to Setup

```
$ git clone git@github.com:cam-inc/viron.git
$ cd viron
$ npm install .
```

## How to Develop

```
$ cd path/to/viron/local/repository
$ npm run dev
```

[https://localhost:8080](https://localhost:8080)にアクセス。

## How to Develop(with static server separated)

シェルを2つ(A and B)起動し、

Aにて
```
$ cd path/to/viron/local/repository
$ cd demo
```

[demo](https://github.com/cam-inc/viron/tree/develop/demo#start-on-docker)を　参考にして`.env`を作成する。`.env`ファイル内の値はチームメンバーに聞いて下さい。

```
$ npm run dressup
```

Bにて
```
$ cd path/to/viron/local/repository
$ npm run start
```

[https://localhost:8080](https://localhost:8080)にアクセス。

## How to Build

```
$ cd path/to/viron/local/repository
$ npm run build
```

`dist`配下に生成物が展開されます。

## How to Release
権限も持つGitHubアカウントのみがリリース作業を行えます。まず、テスト公開します。

```
$ cd path/to/viron/local/repository
$ npm run release:beta
```

[ここ](https://cam-inc.github.io/viron/beta)にアクセスして動作確認。問題なければ本番公開を行います。

```
$ npm version [major|minor|patch]
$ git push origin develop
$ npm run release:latest
```

---------------------


### NOTE: swagger-client(swagger-js) ビルド手順

3.xのビルド済ファイルが存在しないので、手動でビルドしてdist/swagger-client.jsに配置する。

node.js v0.6で下記の作業はする必要がある


```
$ git clone https://github.com/swagger-api/swagger-js
$ swagger-js
$ npm install
$ npm run build-bundle
$ ls browser/swagger-client.js
```
