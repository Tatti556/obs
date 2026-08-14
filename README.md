# obs

## ただのvsc用のメモ

了解。**Windows 11の会社PCでも、管理者権限なしでuvを使える可能性は高い**です。

uvの公式スタンドアロンインストーラーは、既定でユーザーの実行ファイル用ディレクトリに入るため、通常は管理者権限を必要としません。Windowsも正式対応です。([Astral Docs][1])

PowerShellなら、公式手順はこれです。

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

その後、

```powershell
uv --version
```

で確認します。([Astral Docs][2])

Python 3.13もuv側で、

```powershell
uv python install 3.13
```

とすれば、システム全体ではなくuv管理領域へ導入できます。uvは既存のPythonがあればそれを利用することもできます。([Astral Docs][3])

Windowsではプロジェクトの仮想環境は概ね、

```text
project
└─ .venv
   └─ Scripts
      └─ python.exe
```

となります。VS Codeでも選ぶInterpreterはLinuxの`.venv/bin/python`ではなく、

```text
.venv\Scripts\python.exe
```

です。([Astral Docs][4])

会社PCで一番の問題は、管理者権限より**会社側の制限**です。特に、PowerShellスクリプト実行禁止、外部URLからのダウンロード禁止、AppLocker/EDRによる未知の実行ファイル禁止、PyPIへのアクセス禁止、社内プロキシや独自証明書、などがあると止まります。uvは企業プロキシの独自CAが必要な環境向けにWindowsのシステム証明書ストアを使う設定も持っています。([Astral Docs][5])

なので、会社PCでの理想形はこうです。

```text
Windows 11
│
├─ 会社管理領域
│   └─ 触らない
│
└─ 自分のユーザー領域
    ├─ uv
    ├─ uv管理 Python 3.13
    │
    └─ Projects
        └─ project-a
            └─ .venv
                └─ Scripts\python.exe
```

今回Kubuntuで練習した考え方とほぼ同じです。違うのはパス表記だけです。

もし会社PCで許可されているなら、最初は次の順番で確認するのが安全です。

```powershell
uv --version
uv python list
uv python install 3.13
```

その後、

```powershell
mkdir $HOME\Projects
cd $HOME\Projects

uv init --no-package uv-practice
cd uv-practice

uv python pin 3.13
uv sync
uv run python --version
```

ここまで通れば、**管理者権限なしでも、会社のWindows 11上で今回とほぼ同じuv開発環境を構築できます**。

なお、会社PCではインストールスクリプトを勝手に実行するより、社内のソフトウェア導入規程に抵触しないかだけは先に確認した方がいいです。技術的に動くかと、会社として許可されているかは別問題です。

[1]: https://docs.astral.sh/uv/getting-started/installation/?utm_source=chatgpt.com "Installation | uv"
[2]: https://docs.astral.sh/uv/?utm_source=chatgpt.com "uv"
[3]: https://docs.astral.sh/uv/guides/install-python/?utm_source=chatgpt.com "Installing and managing Python | uv - Astral Docs"
[4]: https://docs.astral.sh/uv/guides/integration/jupyter/?utm_source=chatgpt.com "Using uv with Jupyter"
[5]: https://docs.astral.sh/uv/concepts/authentication/certificates/?utm_source=chatgpt.com "TLS certificates | uv"
