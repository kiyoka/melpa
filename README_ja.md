# MELPA

[![Build Status](https://github.com/melpa/melpa/workflows/CI/badge.svg)](https://github.com/melpa/melpa/actions)

[英語版](README.md)

MELPAは、`package.el`と互換性のあるEmacs Lispパッケージの成長するコレ
クションであり、アップストリームのソースコードから簡単なレシピを使って
自動的にビルドされます。(`el-get`のサーバーサイドバージョン、または
[Homebrew]と考えてください。)

パッケージは一日を通じて定期的に更新されます。

利用可能なパッケージを閲覧するには、[アーカイブインデックスページ][MELPA]をチェックしてください。

パッケージを追加するには、新しいレシピをプルリクエストとして送信するだけです。詳細については、以下をお読みください。

## 目次

* [使用方法](#使用方法)
* [貢献方法](#貢献方法)
* [レシピフォーマット](#レシピフォーマット)
* [ビルドスクリプト](#ビルドスクリプト)
* [API](#api)
* [設定](#設定)
* [ミラー](#ミラー)
* [About](#about)

## 使用方法

MELPAリポジトリを使用するには、`package.el`が組み込まれたEmacs（つまり、Emacs 24.1以上）が必要です。TLSサポートをテストするには、HTTPS URLにアクセスしてください。例えば、`M-x eww RET https://wikipedia.org RET`と入力してください。

以下のように、 `init.el` もしくは `.emacs` ファイルの `(require 'package)` の後、`package-initialize` の前に、 `package-archives` にエントリーを追加することで、MELPAからパッケージをインストールすることができます。

```elisp
(require 'package)
(add-to-list 'package-archives '("melpa" . "https://melpa.org/packages/") t)
(package-initialize)
```

```elisp
(require 'package)
(add-to-list 'package-archives '("melpa" . "https://melpa.org/packages/") t)
;; Comment/uncomment this line to enable MELPA Stable if desired.
;; See `package-archive-priorities` and `package-pinned-packages`.
;; Most users will not need or want to do this.
;; (add-to-list 'package-archives
;;              '("melpa-stable" . "https://stable.melpa.org/packages/") t)
(package-initialize)
```

その後、`M-x package-list-packages` を使って、MELPAや他の場所からパッケージを閲覧してインストールしてください。

注意：パッケージを `M-x package-install` や同様のコマンドでインストールする前に、EmacsがMELPAパッケージリストを取得していることを確認するために、 `M-x package-refresh-contents` や `M-x package-list-packages` を実行する必要があります。

### MELPA Stable

MELPAのパッケージは、上流リポジトリの最新パッケージソースコードから直接ビルドされますが、バージョンタグが存在する場合には、それらのリポジトリの最新のタグ付きコードに対応するパッケージもビルドして公開しています。これらのパッケージは、[MELPA Stable]と呼ばれる別のパッケージアーカイブに公開されます。ほとんどのユーザーは、MELPA StableよりもMELPAを好むべきです。

いくつかの注意事項：

* もし元のMELPAサーバを`package-archives`に残しておく場合、デフォルトでパッケージの*開発版*が提供されます。開発版はバージョンが高いため、安定版ではありません。

* もしEmacsが`package-pinned-packages`という変数（24.4以降で利用可能）や `package-archive-priorities`を持っている場合は、必要に応じてこれらの変数をカスタマイズまたは変更できます。

* [`package-filter`]パッケージを使用することができます。当社が提供しています。

* すべてのパッケージを削除してから再インストールすることをお勧めします。MELPAから既にインストールされているパッケージは、バージョン番号の扱い方のために安定版に「更新」されることはありません。

MELPAのメンテナーはMELPA Stableを自身で使用しておらず、その使用を特に勧めていません。

## 貢献方法

[CONTRIBUTING.org]ドキュメントを見てください。

[CONTRIBUTING_ja.org]ドキュメントを見てください。(こちらは日本語バージョンです)

## レシピフォーマット

パッケージは `recipes` ディレクトリのファイルによって指定されます。次のフォームを使用して、`recipes` 以下に新しいファイルを追加することで、新しいパッケージを追加できます（`[...]` はオプションまたは条件付き値を示します）。

```elisp
(<package-name>
 :fetcher [git|github|gitlab|codeberg|sourcehut|hg]
 [:url "<repo url>"]
 [:repo "user-name/repo-name"]
 [:commit "commit"]
 [:branch "branch"]
 [:version-regexp "<regexp>"]
 [:files ("<file1>" ...)]
 [:old-names (<old-name> ...)])
```

* 「`package-name`」は、指定されたパッケージと同じ名前を持つLISPのシンボルです。

* `fetcher` は、パッケージがメンテナンスされているリポジトリの種類を指定します。

  MelpaはGitとMercurialのバージョン管理システムをサポートし、それらのための一般的なフェッチャータイプである `git` と `hg` を提供しています。これらのフェッチャーのいずれかを使用する場合、 `:url` プロパティを指定する必要があります。

  Melpaは、特定のGitフォージ（「Gitリポジトリホスティングプラットフォーム」とも呼ばれます）用の専用のフェッチャーも提供しています。これらは、汎用の「git」フェッチャーよりも常に優先すべきです。専用のフェッチャーを使用する場合は、`:url`ではなく`:repo`を指定する必要があります。現在、これらのGitフォージフェッチャーが存在します：[`github`]、[`gitlab`]、[`codeberg`]、[`sourcehut`]。

  Mercurialには専用のフェッチャーがありません。フォージがGitとMercurialの両方をサポートしている場合、それぞれのフェッチャーはGitのリポジトリにしか使用できません。Mercurialのリポジトリには常に `hg` フェッチャーを使用してください。

* `:url`はバージョン管理リポジトリのURLを指定します。これは汎用的な `git` と `hg` フェッチャーに必要であり、フォージ固有のフェッチャーでは無効です。

* `:repo`は、特定のフォージの取得機能で使用されるリポジトリを指定し、`user-name/repo-name`の形式をとります。フォージに固有のフェッチャーには必須であり、汎用フェッチャーでは無効です。

  SourcehutのURLのユーザー名は `~` でプレフィックスされることに注意してください。このプロパティの値には `~` を省略する必要があります。

* `：commit`は、Gitリポジトリをチェックアウトするために使用するコミットを指定します。
`upstream`が元のリポジトリであるリポジトリで、値は `git reset`に渡されます。
したがって、特定のコミットを指している場合はSHAであるか、 `origin/`で接頭辞を付けた完全なrefであるかのどちらかです。
`git`ベースのフェッチャーによってのみ使用されます。

* `:branch`は、使用するGitリポジトリのブランチを指定します。これは`:commit`のようですが、自動的に「origin/」の接頭辞が追加されます。デフォルトのブランチ以外のブランチを使用する場合は、必ず指定する必要があります。

* `:version-regexp`は、リポジトリのタグからバージョン文字列を抽出するための正規表現です。デフォルトでは、`1.0`、`R16`、`v4.3.5`などの通常のバージョンタグにマッチするので、必要な場合を除いて上書きしないでください。"OTP-18.1.5"のような異常なタグの場合、"OTP-"の接頭辞を削除するために、`:version-regexp "[^0-9]*(.*)"`を追加することがあります。正規表現のキャプチャされた部分は、Emacsの`version-to-list`関数で解析可能である必要があります。

* `:files`オプションのプロパティは、パッケージを構築するために使用されるEmacs Lispライブラリとinfoファイルを指定するオプションです。通常は、以下に示すデフォルト値で十分であるため、上書きしないでください。

  ```elisp
  '("*.el" "lisp/*.el"
    "dir" "*.info" "*.texi" "*.texinfo"
    "doc/dir" "doc/*.info" "doc/*.texi" "doc/*.texinfo"
    "docs/dir" "docs/*.info" "docs/*.texi" "docs/*.texinfo"
    (:exclude
     ".dir-locals.el" "lisp/.dir-locals.el"
     "test.el" "tests.el" "*-test.el" "*-tests.el"
     "lisp/test.el" "lisp/tests.el" "lisp/*-test.el" "lisp/*-tests.el"))
  ```

  Emacs Lispのライブラリはリポジトリのルートまたは `lisp/` ディレクトリに配置する必要があることに注意してください。テストファイルは `test/` ディレクトリに配置し、機能を提供しないようにする必要があります。同様に、 `NAME-pkg.el` はライブラリではないため、 `lisp/` にライブラリがある場合でも、ルートディレクトリに配置した方が良いかもしれません。

  リポジトリ内にはサードパーティのライブラリやテストユーティリティを追跡しないでください。それを絶対に行わなければならない場合は、その目的に専用のディレクトリにこれらのファイルを配置し、`.nosearch`という名前のファイルと一緒に置いてください。後者は、さまざまなツールが含まれるディレクトリを`load-path`に追加するのを防止したり、その他のトラブルを回避するためのファイルです。

  `:files` リストの要素はグロブ展開され、新しいパッケージのルートにコピーされるパスのリストが作成されます。これは、 `lisp/foo.el` のようなファイルは、新しいパッケージでは `foo.el` になることを意味します。宛先のサブディレクトリを指定するには、 `(TARGET-DIR SOURCE-PATH ...)` の形式のリスト要素を使用してください。

  特定のパスを除外するには、`(:exclude SOURCE-PATH ...)`を使用します。`:exclude`で始まる要素は1つだけであり、最後の要素である必要がありますが、現時点ではそれは強制されていません。

  もしもあなたのパッケージがいくつかの追加ファイルを要求する場合、しかしデフォルトの場合には問題がない場合は、`:files` リストの最初の要素として特別な要素 `:defaults` を使用してください。これにより、上記に示されたデフォルト値が指定されたファイルリストの先頭に追加されます。例えば、 `:files (:defaults "snippets")` は、`snippets` サブディレクトリがデフォルトに加えてコピーされるようにします。

  **警告：** `:files`の要素は順番に処理されなくなりました。これらのグロブを`git log`または`hg log`に提供して、関連するファイルに最後に触れたコミットを確認します。これらのコマンドは残念ながら、すべての除外グロブをすべての含まれるグロブの後に処理します。したがって、`:defaults`に現れる`:exclude`要素を、`:files`の後の要素で上書きすることはできません。これは、名前が`-test`で終わるパッケージは`：defaults`を使用できないことを意味します。同様に、*ライブラリ*（テストを実装するファイルとは異なる）の名前が`-test.el`で終わる場合、`：defaults`は使用できません。

  **警告：** 適切なコミットが決定されたら、 `file-expand-wildcards` が各グロブにマッチするファイルを決定するために使用されます。残念ながら（シェルとは異なり）、 `*` で始まるグロブは `.` で始まるファイル名にもマッチする場合があります。したがって、それらが含まれないように除外用のグロブを追加する必要があるかもしれません。 `:defaults` は `.dir-locals.el` を除外するように注意しています。 `:defaults` を使用しない場合は、それを明示的に除外する必要があるかもしれません。

* `:old-names`は、パッケージの以前の名前を指定します。値はシンボルのリストです。

### 例：シングルファイルリポジトリ

`smex`は、2つのファイルが含まれているリポジトリです：

* `README.markdown`
* `smex.el`

`.el`ファイルが1つしかないため、このパッケージに必要なのは`:fetcher`と`:repo`だけです。

```elisp
(smex :fetcher github :repo "nonsequitur/smex")
```

### 例：リポジトリ内の複数のパッケージ

リポジトリには、`mypackage.el`、`helm-mypackage.el`、`persp-mypackage.el`という3つのライブラリが含まれていると仮定します。後者2つのライブラリはオプションであり、`helm`と/または`perspective`パッケージを使用したくないユーザーは、`mypackage`をインストールするためにそれらを強制的にインストールする必要はありません。これらのライブラリは、個別のパッケージとして配布する必要があります。

3つのパッケージは、`recipes/mypackage`、`recipes/helm-mypackage`、そして`recipes/persp-mypackage`の3つの別々のファイルで宣言する必要があります。

```elisp
(mypackage
 :fetcher github
 :repo "someuser/mypackage"
 :files ("mypackage.el"))
```

```elisp
(helm-mypackage
 :fetcher github
 :repo "someuser/mypackage"
 :files ("helm-mypackage.el"))
```

```elisp
(persp-mypackage
 :fetcher github
 :repo "someuser/mypackage"
 :files ("persp-mypackage.el"))
```

### 例：複数のディレクトリ内の複数のファイル

リポジトリ内の多数のサブディレクトリからパッケージを作成する特別な場合があり、宛先のサブディレクトリを明示的に設定する必要がある場合があります。

`flymake-perlcritic`のレシピを検討すると、

```elisp
(flymake-perlcritic
 :fetcher github
 :repo "illusori/emacs-flymake-perlcritic"
 :files ("*.el" ("bin" "bin/flymake_perlcritic")))
```

パッケージ構造が次のようになります。

```
flymake-perlcritic-YYYMMDD
|-- bin
|   `-- flymake_perlcritic
|-- flymake-perlcritic-pkg.el
`-- flymake-perlcritic.el
```

`:files`でリストを指定する場合、最初の要素が宛先ディレクトリとなります。

しかし、おそらくパッケージのルートに`snippets`ディレクトリ全体をコピーしたいと考える場合は、より良い解決策があります。`pony-mode`レシピを考慮してください。

```elisp
(pony-mode
 :fetcher github
 :repo "davidmiller/pony-mode"
 :files ("src/*.el" "snippets"))
```

これは、このようなパッケージを生成します。

```
pony-mode-YYYYMMDD
|-- pony-mode-pkg.el
|-- pony-mode.el
|-- pony-tpl.el
`-- snippets
    |-- html-mode
    |   |-- bl
    |   |-- ex
    |   |-- for
    |   |-- if
    |   |-- loa
    |   |-- sup
    |   |-- testc
    |   `-- {{
    `-- python-mode
        |-- auth-view
        |-- bn
        |-- model
        |-- modelform
        |-- render-to
        |-- testc
        `-- view
```

## ビルドスクリプト

MELPAのビルドは、ルートリポジトリディレクトリに含まれる `Makefile` を使用することに基づいています。以下に、`Makefile` で受け入れられるアクションが説明されています。

* `all` — `recipes/`ディレクトリ内のすべてのパッケージをビルドし、[MELPA]ウェブサイトの`index.html`ファイルをコンパイルします。
* `recipes/<NAME>` — `<NAME>` のレシピをビルドします。ビルドされたパッケージは、レシピで指定されたファイルのうち少なくとも1つを変更した最新のコミットの日付に対応するバージョンで、`packages/`フォルダに格納されます。日付は、`%Y%m%d`形式で指定されます。
* `json` — 全てのJSONファイルをビルドします。
* `archive.json` — コンパイルされた全パッケージのJSONオブジェクトを含む`archive.json`ファイルを構築します。
* `recipes.json` — 構築可能な全パッケージのJSONオブジェクトを含む`recipes.json`ファイルを構築します。
* `clean` — 全てをクリーンアップします。
* `html` — `index.html`をビルドします。
* `clean-working` — `working/`ディレクトリにチェックアウトされた全リポジトリを削除します。
* `clean-packages` — `packages`ディレクトリから全てのコンパイルされたパッケージを削除します。
* `clean-json` — 全てのJSONファイルを削除します。

注意してください。これらのスクリプトは、Emacs 24などに`package.el`がインストールされているEmacsが必要です。古いバージョンのEmacsを使用している場合は、[こちら][package-old]から適切な`package.el`を入手できます。

## API

リポジトリのすべてのコードは、`package-build/package-build.el`というファイルに含まれています。そのコードは、[別個のリポジトリ][`package-build`]で管理されています。MELPAリポジトリのバージョンは、`git subtree`を使ってインポートされます。

### 関数

* `(package-build-all)` — パッケージビルドのレシピが指定されたディレクトリ内のすべてのレシピのパッケージをビルドします。ディレクトリは `package-build-recipes-dir` で指定されます。

* `(package-build-archive NAME)` — シンボル `NAME` によって指定されたパッケージをビルドするための対話型 Emacs Lisp 関数です。パッケージは `package-build-working-dir` でステージングされ、ビルドされたパッケージは `package-build-archive-dir` で指定されたディレクトリに置かれます。パッケージは、アップストリームパッケージリポジトリへのコミットに基づいて、パッケージファイルへの最新のコミット日付に基づいてバージョン付けされます。複数のファイルから構成されるパッケージについては、`<NAME>-pkg.el` ファイルが自動生成され、リポジトリ内に存在する場合は `<NAME>-pkg.el`、`<NAME>.el`、`<NAME>-pkg.el.in` を検索して、*description*、*version*、および*requires*情報が決定されます。

### 変数

* `package-build-working-dir` — ビルドされているパッケージのリポジトリとパッケージディレクトリを含むステージングエリア。
* `package-build-archive-dir` — `archive-contents`とビルドされたパッケージを保存する場所。
* `package-build-recipes-dir` — MELPA互換のレシピが含まれるディレクトリ。詳細については、[レシピフォーマット](#レシピフォーマット)セクションを参照してください。

## 設定

パッケージはデフォルトで `packages/` ディレクトリに格納されます。
これは `package-build-archive-dir` 変数を使用して設定できます。

リポジトリはデフォルトで `working/` ディレクトリにチェックアウトされます。
これは `package-build-working-dir` 変数を使用して設定できます。

## ミラー

melpa.orgがダウンしている場合でも、公式のミラーサイトが利用可能であり、パッケージをインストールできます。
以下は、MELPAおよびMELPA Stable用のHTTP / HTTPS URLを `package-archives` で使用するためのものです：

* http://www.mirrorservice.org/sites/melpa.org/packages/
* https://www.mirrorservice.org/sites/melpa.org/packages/
* http://www.mirrorservice.org/sites/stable.melpa.org/packages/
* https://www.mirrorservice.org/sites/stable.melpa.org/packages/

以下が変換結果です。

パッケージのみがミラー化され、ウェブサイトのフロントエンド自体はミラー化されません。

私たちは、私たちのパッケージの非公式なミラーの内容については一切の責任を負いません。

あなた自身のミラーを開始するには、`rsync`を使用してください。
```
rsync -avz --delete rsync://melpa.org/packages/ snapshots/
rsync -avz --delete rsync://melpa.org/packages-stable/ releases/
```

## About

*MELPA* とは、もし簡潔な表現が好きでなければ、*Milkypostman's ELPA* または *Milkypostman's Experimental Lisp Package Archive* の略称です。

[CONTRIBUTING.org]: CONTRIBUTING.org
[CONTRIBUTING_ja.org]: CONTRIBUTING_ja.org
[MELPA]:            https://melpa.org/
[MELPA Stable]:     https://stable.melpa.org/
[`package-build`]:  https://github.com/melpa/package-build/

[`el-get`]:         https://github.com/dimitri/el-get/
[Homebrew]:         https://brew.sh/
[`git`]:            https://git-scm.com/
[`github`]:         https://github.com/
[`gitlab`]:         https://gitlab.com/
[`codeberg`]:       https://codeberg.org/
[`sourcehut`]:      https://git.sr.ht/
[`hg`]:             https://www.mercurial-scm.org/
[`package-filter`]: https://github.com/milkypostman/package-filter/
[package-old]:      https://git.savannah.gnu.org/gitweb/?p=emacs.git;a=blob_plain;hb=ba08b24186711eaeb3748f3d1f23e2c2d9ed0d09;f=lisp/emacs-lisp/package.el
