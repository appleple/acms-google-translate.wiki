# 開発者用ドキュメント

## 概要

Google Translate API を使ってエントリーを多言語化する拡張アプリです。

以下の機能を追加できます。

- エントリー（記事）の多言語化

## Requirement

- nodenv
- composer

## インストール

### 1. npmパッケージをインストールする

```sh
npm ci
```

### 2. 拡張アプリのセットアップ

```sh
npm run setup
```

## 開発
開発時に使用するコマンド

### phpシンタックスチェックを使用する

```sh
composer lint
```

### phpフォーマッタを使用する

```sh
composer format
```

## リリース

リリース時の手順

### 1. リリース用のコマンドを実行

以下はパッチバージョンの場合です。

```sh
npm run release:patch
```


### 2. リリースノートの作成

GitHubのリリースノート機能を活用して変更点をリリースノートに記述します。


