# Python 3.7.3 → 3.12 移行案

対象: `Docker_Python`（Dockerfile + requirements.txt の環境定義リポジトリ。アプリコードは含まない）

## 概要

- ベースイメージを `python:3.7.3` → `python:3.12` に更新
- `requirements.txt` は「直接依存のみをピン留めし、推移的依存は pip の解決に任せる」方針に変更（旧ファイルは推移的依存まで全てピン留めされていたため、1つ上げると全体が衝突する状態だった）
- 提案する組み合わせは Python 3.12.3 の venv で `pip install -r requirements.txt` が最後まで通り、`pip check` で衝突なし、全パッケージの import が成功することを確認済み
- **Docker 実ビルドは未実施**（検証環境に Docker が無いため）。マージ前に手元で `docker build` の確認を推奨
- **Dependabot アラートが消えるかは未検証**（アラート詳細は GitHub へのサインイン必須で確認できなかった）

## 直接依存の移行表

| パッケージ | 旧 | 新 | 互換性の注意点 |
|---|---|---|---|
| aiohttp | 3.6.2 | 3.10.11 | line-bot-sdk 3.14.0 が `aiohttp>=3.10.9` を要求するため 3.10.11 を選択。3.7→3.8 で非推奨化された API があるため、古い書き方をしている場合は要確認 |
| Flask | 1.1.1 | 3.0.3 | 破壊的変更あり。`flask.escape` / `flask.Markup` の削除、`before_first_request` の削除（2.3 で廃止）など。拡張も合わせて更新が必要 |
| Flask-API | 2.0 | **削除** | 3.1 でも Werkzeug 3.0 で削除された `werkzeug.urls.url_decode_stream` を import しており、Flask 3 / Werkzeug 3 系では import 時点で壊れる（実測で確認）。メンテナンスも止まっているため外した。代替は素の Flask + `jsonify`、または flask-restx 等への移行を検討 |
| Flask-Cors | 3.0.8 | 5.0.0 | Flask 3 対応版。基本的な使い方はほぼ同じ |
| line-bot-sdk | 1.15.0 | 3.14.0 | **v3 は全面刷新**。`linebot.models` 中心の旧 API から `linebot.v3` 配下の新 API へ移行が必要で、コード修正なしでは動かない |
| line-bot-sdk-extra | 0.1.2 | 0.1.2（据え置き） | 新版が出ていない。Python 3.12 へのインストールと import（`linebotx`）は成功したが、line-bot-sdk v3 との実動作は未検証。v3 の公式 SDK が非同期対応を進めているため、将来的には置き換え候補 |
| matplotlib | 3.1.2 | 3.9.2 | 非推奨 API の削除が多数。`plt` まわりの古い引数指定に注意 |
| numpy | 1.22.0 | 2.1.3 | **numpy 2.0 で破壊的変更**。`np.float_` / `np.unicode_` 等の削除、型昇格ルール（NEP 50）の変更。pandas 2.2.3 が対応する範囲で選択 |
| pandas | 0.25.3 | 2.2.3 | **破壊的変更が最も大きい**。`DataFrame.append` の削除（→ `pd.concat`）、`iteritems` の削除、copy-on-write 前提の挙動変化、文字列 dtype まわりなど。0.25 時代のコードは要修正が前提 |
| Pillow | 9.5.0 | 13.0.0 | Dependabot PR #21 が提案していた版。Python 3.11+ が必要で、今回の Python 更新で初めて入れられるようになった。`Image.ANTIALIAS` 等の旧定数は削除済み（→ `Image.Resampling.LANCZOS`） |
| psycopg2 / psycopg2-binary | 2.8.4（両方） | psycopg2-binary 2.9.10 のみ | 両方入れるのは冗長で、ソース版 psycopg2 はビルドに libpq-dev 等が必要。wheel のある binary 版のみに統一。将来は psycopg（v3）への移行も候補 |
| pytest | 5.3.2 | 8.3.4 | フィクスチャや警告まわりの仕様変更あり。古いプラグインは要更新 |
| requests | 2.22.0 | 2.32.3 | 基本互換。urllib3 2.x が入る点に注意 |
| selenium | 3.141.0 | 4.26.1 | **Selenium 4 で API 刷新**。`find_element_by_*` 系の削除（→ `find_element(By.X, ...)`）、ドライバ管理は Selenium Manager が自動化 |
| sqlite3-api | 1.0.4 | 1.0.4（据え置き） | 新版なし。Python 3.12 で wheel ビルド・import 成功を確認。標準ライブラリ `sqlite3` で代替可能か要検討 |
| twitter | 1.18.0 | 1.19.6 | メンテナンスがほぼ止まっているライブラリ。インストール・import は成功したが、現行の X API 仕様で実用できるかは未検証 |

## 推移的依存ピン留めの扱い

旧 requirements.txt にあった以下のピン留めは、直接依存ではないため削除し、pip の解決に任せる形にした。
将来の Dependabot 更新もこの方が衝突しにくい。再現性を厳密にしたい場合は、ビルド後に `pip freeze` の結果を別ファイル（例: `requirements.lock.txt`）として固定する運用を推奨。

- 削除した推移的ピン留め: async-timeout, atomicwrites, attrs, certifi, chardet, Click, colorama, cycler, idna, itsdangerous, Jinja2, kiwisolver, MarkupSafe, more-itertools, multidict, packaging, pluggy, py, pyparsing, python-dateutil, pytz, urllib3, wcwidth, Werkzeug, yarl
- 不要化により削除: `future`（Python 2 互換用）、`six`（同）、`importlib-metadata` / `zipp`（標準ライブラリ化）、`pip` / `setuptools` のピン留め（イメージ側の更新に任せる）
- 旧 Dockerfile の `pip install --extra-index-url=https://gergely.imreh.net/wheels/ numpy` は、公式 wheel が充実した現在は不要なため削除。`apt-get update` も、インストールするものが無いため削除

## 検証結果

- Python 3.12.3 venv で `pip install -r requirements.txt` 成功（全15パッケージ＋推移的依存）
- `pip check`: No broken requirements found
- 全パッケージの import 成功（aiohttp, flask, flask_cors, linebot, linebotx, matplotlib, numpy, pandas, PIL, psycopg2, pytest, requests, selenium, sqlite3_api, twitter）
- 検証過程で見つけた問題:
  - aiohttp 3.10.5 は line-bot-sdk 3.14.0 の要求（`>=3.10.9`）と衝突 → 3.10.11 に上げて解消
  - Flask-API 3.1 はインストール自体は通るが import で失敗 → 削除（上表参照）

## 未検証事項

- Docker 実ビルド（検証環境に Docker が無いため。`docker build --no-cache --network=host -t python_template .` での確認を推奨）
- Dependabot アラートの解消有無（アラート詳細はサインイン必須で確認不可）
- この環境を使うアプリ側コードの動作（リポジトリにコードが無いため。特に pandas / selenium / line-bot-sdk の破壊的変更の影響は利用側で要確認）
