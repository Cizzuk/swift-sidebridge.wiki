[Side Search](https://github.com/Cizzuk/Side-Search) 3.0以降では、Side Bridgeと呼ばれるエンドポイントを用意することで、任意のアシスタントをSide Searchで利用できるようになります。

Side SearchとSide Bridgeは、Side Bridge ProtocolというシンプルなJSON API仕様に則って通信を行うことができます。

このWikiでは、Side Bridge Protocolのバージョンごとの仕様を簡単にまとめています。

## バージョンごとのページ一覧

- [v1.0](v1.0)

## バージョンについて

メジャーバージョンが異なる場合は互換性がありません。マイナーバージョンのみが異なる場合はSide Searchクライアントが新しい場合は互換性があります。

例えば以下のような場合は互換性があります。

- Side Searchのプロトコルバージョンが、**v1.1**
- Bridgeのプロトコルバージョンが、**v1.0**

以下のような場合は一部の`options`などが使用できないなどの問題がある場合があります。

- Side Searchのプロトコルバージョンが、**v1.0**
- Bridgeのプロトコルバージョンが、**v1.1**

以下のような場合は互換性がありません。

- Side Searchのプロトコルバージョンが、**v2.0**
- Bridgeのプロトコルバージョンが、**v1.0**

## 関連リポジトリやリンク

- Side Search
  - Side Bridgeと通信を行う主要なクライアント
  - [Webページ](https://cizzuk.net/projects/sidesearch/)
  - [GitHub](https://github.com/Cizzuk/Side-Search)
- swift-sidebridge
  - Side Bridge Protocolの仕様に則った構造体などを提供するSwift Package
  - [GitHub](https://github.com/Cizzuk/swift-sidebridge)
- sidebridge-yamabico
  - Side BridgeをNode.js/TypeScriptで実装したデモプロジェクト
  - [GitHub](https://github.com/Cizzuk/sidebridge-yamabico)
