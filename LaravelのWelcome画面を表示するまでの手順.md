このドキュメントは、みんなのPHPという書籍の第6章 第1節の補足情報となります。  
書籍の通りコマンド等を実行していただければ、簡単にLaravelをはじめられることがわかっていただけたのではないかと思いますが、実際にそのような環境にするまでの手順というのを、コミットログからのみで推察するのはこんなんではないかなと思っていました。

ですので、このドキュメントでは実際にこのリポジトリの first commitができるまでの手順を記載させていければと思います。

## 必要環境

* Git(2.22.0)
* Docker(18.09.2) ・Docker Compose(1.23.2)
* Docker

※括弧内は筆者の執筆時点におけるそれぞれの ツールのバージョン情報です(OSはmacOS 10.14.5 Mojave)。

### なぜDockerを使うのか？？

今回は、 `php` や `composer` などをMacなどのマシン上にインストールされているものを直接使わず、Dockerのコンテナを経由して実行していきます。
これは、環境によってビルド結果やインストールされるパッケージに若干の違いが生じてしまったり、各人（筆者とみなさまだったり、みなさまのチームメンバーであったり）の開発環境における差異によって生じる問題をなるべくなくすためにDockerを利用した形でまとめています。

## LaravelのWelcome画面を表示する

### `composer` の Dockerコンテナのダウンロード

下記のコマンドを実行し、`composer`のDockerコンテナをダウンロードします。

```
docker pull composer:1.8.5
```

`composer` のコンテナ内で使われているPHPのバージョンを確認するには、

```
% docker run --rm composer:1.8.5 php -v
PHP 7.3.6 (cli) (built: May 31 2019 23:48:53) ( NTS )
Copyright (c) 1997-2018 The PHP Group
Zend Engine v3.3.6, Copyright (c) 1998-2018 Zend Technologies
    with Zend OPcache v7.3.6, Copyright (c) 1999-2018, by Zend Technologies
```

のようにコマンドを実行することで確認できます。

PHPの最新バージョンや自分の使いたいバージョンを確認したり、`Laravel`で必要なPHPのバージョンを確認しながら適宜修正してください。

## Laravelのインストール

下記のコマンドを実行し、Laravelをインストールします。  

### 適当なディレクトリを作成し、移動する

```
mkdir/path/to/laravel
cd /path/to/laravel
```

今回は、 `/tmp/my-first-laravel` という名前のディレクトリを作成したとして、以降進んでいきます。

### Laravelをインストールする

```
cd /tmp/my-first-laravel
docker run --rm -it -v ${PWD}:/opt/project -w /opt/project composer:1.8.5 composer create-project --prefer-dist laravel/laravel src "5.8.17"
```

ここでは `composer` の `create-project` を利用してLaravelをインストールします。

## 初期コミットの作成

Laravelをインストールした時点で、初期コミットを作成してしまいます。

```
git init
git add .
git commit -m "Laravelをインストール"
```

## .gitignoreの編集

後から面倒になると大変ですので、最初に `.gitignore` に設定しておいた方が良さそうなものを編集・追記してしまいます。

```
# Customs
.DS_Store
Thumbs.db
Desktop.ini
```

上記を `.gitignore` に追加します。  
その他、みなさまがいつも追加しているものに関しては、このタイミングで設定しておくとよいでしょう。

```
git add .gitignore
git commit -m ".gitignoreを編集"
```

としてコミットを追加します。

## 開発環境用のファイルを追加する

ここからは実際に開発環境として動かすためのファイルを追加していきます。  
基本的には下記のようなことを念頭において手順を進めていきます。

* Docker環境で動かすこと
* `docker-compose` の実行などは `make` コマンドでラップすること
* なるべく本番環境でもコンテナをそのまま使えるようにすること

### Dockerfileの作成

Dockerfileを置く場所として、ディレクトリの下に `docker` ディレクトリを作成します。

```
mkdir docker
mkdir docker/php-cli
mkdir docker/php-fpm
mkdir docker/nginx
```

それぞれのディレクトリの説明については順をおって説明していきます。

### PHP用のDockerfileを作成する

今回は `php-cli` と `php-fpm` で別々のコンテナを作成するようにしていきます。

* `php-cli`
  * コマンドライン用
  * PHPUnitやPHP CodeSnifferなどを実行したい場合、このコンテナを経由する
* `php-fpm`
  * Web用
  * 必要であればXdebugを入れたりする
    * Xdebugを入れたいのは開発環境だけだったりするので、その場合は `php-fpm-debug` などの別のコンテナを作って対応するのが良いかもしれません

こうすることで、実際に本番環境にデプロイする `php-fpm` には必要ない拡張などがある場合に、 `php-cli` のみにそのような拡張をいれられるようにすることで、本番環境にデプロイされる `php-fpm` のコンテナをシンプルに作成することができます。

それぞれベースとするコンテナのPHPのバージョンが揃うようにしておくと良でしょう。

#### `php-cli` のDockerfileを作成する

```
touch docker/php-cli/Dockerfile
```

基本的にこのコンテナは `phpunit` や `phpcs` などの実行用のコンテナとして使用します。 

##### docker/php-cli/Dockerfile

```
FROM php:7.3.6-cli-alpine

RUN apk add --no-cache autoconf make gcc g++

RUN pecl install \
    xdebug \
    timecop-beta

RUN docker-php-ext-install pdo_mysql

RUN docker-php-ext-enable xdebug timecop

RUN mkdir -p /app

WORKDIR /app

```

* `php:7.3.6-cli-alpine` を利用する。PHPのバージョンは `composer` のPHPのバージョンと揃えておくのが良い
* `xdebug`,`timecop`のインストール時に必要になるので `make`、 `gcc`、 `g++`　を追加する
  * この辺りが、本番環境では必要がない拡張になると思います
* mysqlへの接続のために `pdo_mysql` をインストール
* WORKDIRを `/app` にするためディレクトリの作成とWORKDIRの指定を行なう

#### `php-fpm` のDockerfileを作成する

##### docker/php-fpm/Dockerfile

```
touch docker/php-fpm/Dockerfile
```

基本的にこのコンテナは `Web` 用のコンテナとして使用します。 
後ほどの説明になりますが、別途 `nginx` のコンテナも用意します。

```
FROM php:7.3.6-fpm-alpine

RUN docker-php-ext-install bcmath ctype json mbstring pdo_mysql tokenizer xml

RUN mkdir -p /app

WORKDIR /app

COPY ./src/ /app/

RUN chmod -R a+w storage bootstrap/cache
```

* `php:7.3.7-fpm-alpine` を利用する。PHPのバージョンは `composer` のPHPのバージョンと揃えておくのが良い
* Laravelの動作要件に必要となる拡張をインストール
* WORKDIRを `/app` にするためディレクトリの作成とWORKDIRの指定を行なう
* Laravelのインストールマニュアルにある通り、 `storage` と `bootstrap/cache` のディレクトリに権限を付与する

### nginxのDockerfileを作成する

Web用のリクエストを受け付けるためにnginxのコンテナを用意します。
静的ファイルについてはNginxが受けて返すような想定です。

```
touch docker/nginx/Dockerfile
touch docker/nginx/default.conf
```

`php-fpm` との通信設定のために `default.conf` も用意していきます。

#### Dockerfile

```
FROM nginx:1.16.0-alpine

ENV PHP_FPM_HOST=php-fpm

COPY ./docker/nginx/default.conf /etc/nginx/conf.d/default.conf

RUN mkdir -p /app/public

COPY ./src/public/ /app/public/
```

#### default.conf

```
server {
    listen 80;
    server_name localhost;
    root /app/public;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php$is_args$args;
    }

    location ~ \.php$ {
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass php-fpm:9000;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
    }
}
```
 
 ### docker-compose.ymlの作成
 
 Dockerコンテナを実行するためのdocker-compose.ymlを用意します。

```
touch docker-compose.yml
```

#### docker-compose.yml

```
version: '3'
services:
  composer:
    image: composer:1.8.5
    volumes:
      - './:/app'
  php-cli:
    build:
      context: .
      dockerfile: ./docker/php-cli/Dockerfile
    volumes:
      - './:/app'
  nginx:
    build:
      context: .
      dockerfile: ./docker/nginx/Dockerfile
  php-fpm:
    build:
      context: .
      dockerfile: ./docker/php-fpm/Dockerfile
```

`composer` と `php-cli`のコンテナは必ずカレントディレクトリをマウントしていればよいので、`volume`に指定しています。  
この時点で一度コンテナをビルドしてみましょう。

```
docker-compose build
```

コマンドの実行が完了すると　`laravel_php-fpm`、 `laravel_nginx`、 `laravel_php-cli`の3つのコンテナイメージができていると思います。

```
% docker images | grep laravel
laravel_php-fpm                                                     latest              8419b4b5466e        About a minute ago   116MB
laravel_nginx                                                       latest              f12dda0ccd7c        3 minutes ago        20.9MB
laravel_php-cli                                                     latest              b89ec2c4a0c8        25 minutes ago       276MB
```

上記のように `docker images` のコマンドでコンテナが作成されているのが確認できると思います。

### docker-compose.local.ymlの作成

ローカル環境で実行する場合には、`php-fpm`、 `nginx` のコンテナでカレントディレクトリにあるファイルを読み込む必要があります。
そこで、ローカル環境実行時のための`docker-compose.local.yml` を作っていきます。

#### docker-compose.local.yml

```
version: '3'
services:
  php-cli:
    volumes:
      - './blog:/app'
  nginx:
    ports:
      - "8080:80"
    environment:
      - TZ=${TZ}
    volumes:
      - './blog/public:/app/public'
    links:
      - php-fpm:php-fpm-debug
  php-fpm:
    volumes:
      - './blog:/app'
  mysql:
    build:
      context: .
      dockerfile: ./docker/mysql/Dockerfile
    environment:
      - MYSQL_DATABASE=${MYSQL_DATABASE}
      - MYSQL_USER=${MYSQL_USER}
      - MYSQL_PASSWORD=${MYSQL_PASSWORD}
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}
      - TZ=${TZ}
    volumes:
      - mysql_db:/var/lib/mysql
      - ./docker/mysql/conf.d:/etc/mysql/conf.d
volumes:
  mysql_db:
```

上記の内容で `docker-compose.local.yml` 配置したあと、下記のコマンドを実行してみましょう。

```
docker-compose -f docker-compose.yml -f docker-compose.local.yml up
```

`docker-compose`は`-f`のオプションで設定ファイルを複数指定することができます。  
ここでは、本番で使うことを想定した `docker-compose.yml` とローカル用の`docker-compose.local.yml`を用意しそれぞれを指定しています。
先に設定したYAMLファイルを上書きする形でコマンドは実行されます。

コマンドの実行が完了したら、 `http://localhost:8080` にアクセスするとLaravelが起動しているのがわかると思います。

### Makefileの作成

上記のローカル環境起動用の`docker-compose`コマンドをつどつど実行するのは手間なので、Makefileで実行できるようにしていきます。

```
touch Makefile
```

#### Makefile

```
install:
	docker-compose run --rm composer composer install
	docker-compose build
.PHONY: install

start:
	docker-compose -f docker-compose.yml -f docker-compose.local.yml up -d
.PHONY: start

stop:
	docker-compose -f docker-compose.yml -f docker-compose.local.yml stop
.PHONY: stop

down:
	docker-compose -f docker-compose.yml -f docker-compose.local.yml down
.PHONY: down
```

このファイルを用意しておけば、カレントディレクトリから、  

* `make` or `make install`: `composer install`とコンテナのビルドを実行
* `make start`: ローカル環境を起動する
* `make stop`: ローカル環境を停止する
* `make down`: ローカル環境の削除

を実行することができるようになります。コマンドが短くなってだいぶシンプルになるのではないでしょうか。  
もし、PHPUnitを実行したいとかコード整形を実行したいというような場合は、それを実行するコマンドを `make phpunit` や `make phpcs` のようなコマンドでラップしてあげると、コマンドの実行が捗るのではないかなと思います。

#### `README.md`を修正

README.mdに環境構築の手順等を記載しておきましょう。  
当リポジトリのREADME.mdが参考になるのではないかな？と思います。

https://github.com/Laravel-shibuya/php-for-everyone/blob/master/README.md

README.mdへの記載が終わったら、
```
git add .
git commit -m "開発環境用のファイルを追加する"
```
でコミットします。

### まとめ

以上の手順を行うことで、  
https://github.com/Laravel-shibuya/php-for-everyone/tree/initial
のようなまっさらなプロジェクト環境を作成することができます。  

この状態からさらに、みなさまの環境では必ず使うライブラリなどをインストールしてカスタマイズしていくとよいでしょう。  

また、Laravelのバージョンアップがあった際などには、同様の手順で環境構築をしてみて、ちょっと触ってみるのもいいかもしれませんね！