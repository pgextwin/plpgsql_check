> [!IMPORTANT]
> **このリポジトリはアーカイブ（読み取り専用）されています。**
>
> `pgextwin` における `plpgsql_check` の Windows x64 向け最新バイナリ配布およびビルド管理は、中央リポジトリへ移行しました。今後の最新版取得・お問い合わせは以下の移行先をご利用ください。
>
> - **カタログサイト（日本語）**: https://pgextwin.github.io/catalog/ja/
> - **カタログサイト（English）**: https://pgextwin.github.io/catalog/en/
> - **中央リポジトリ**: https://github.com/pgextwin/build
> - **最新バイナリ（中央 Releases）**: https://github.com/pgextwin/build/releases （タグ形式: `plpgsql_check/v<ver>-windows.<n>`）
> - **Windows CLI 配布元**: https://github.com/pgextwin/catalog/releases
> - **不具合報告・お問い合わせ窓口**: https://github.com/pgextwin/build/issues
>
> ※本リポジトリの過去の Release 資産・タグ・ソース履歴は、履歴参照およびライセンス・署名監査証跡の保全のため読み取り専用で残存しています。新規インストール・更新には上記の中央 Releases またはカタログサイトをご利用ください。

# plpgsql_check — Windows x64 バイナリ

[English](README.md) | 日本語

[plpgsql_check](https://github.com/okbob/plpgsql_check)の**非公式Windows x64バイナリ**を配布しています。PL/pgSQL関数を静的に解析し、問題の診断を支援します。

## ダウンロードと対応環境

[最新の公開Release](https://github.com/pgextwin/plpgsql_check/releases/latest)から、利用中のPostgreSQLメジャーバージョンに一致するZIPを選んでください。[過去のReleases](https://github.com/pgextwin/plpgsql_check/releases)も参照できます。PostgreSQL **14〜18**向けの配布状況は[pgextwinカタログ](https://pgextwin.github.io/website/ja/)に掲載しています。PostgreSQL 14のコミュニティサポートは2026年11月12日に終了します。

## インストール

1. PostgreSQL環境のバックアップを取り、[上流ドキュメント](https://github.com/okbob/plpgsql_check)で導入要件を確認します。
2. 既存ファイルの置き換え前にPostgreSQLを停止します。対応するZIPに含まれるlib/とshare/extension/以下を、PostgreSQLの同名ディレクトリに配置します。
3. PostgreSQLを起動し、利用するデータベースで`CREATE EXTENSION plpgsql_check;`を実行します。
4. 関数の検査方法と必要に応じた実行時プロファイリング設定は、上流ドキュメントを参照してください。本番環境に導入する前に、検証環境で動作を確認してください。

ダウンロードしたZIPは、Releaseに掲載された`SHA256SUMS.txt`と照合できます。SPDX形式のSBOM、脆弱性レポート、署名付き証明の提供状況はReleaseで確認できます。

## ライセンス

機能、設定、制限事項は上流の説明を参照してください。本配布は上流公式のWindows版ではありません。再配布条件は同梱のライセンス表記に従います。
