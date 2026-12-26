# Primer Workbench

[![CI](https://github.com/light-suzuki/PrimerWorkbench/actions/workflows/ci.yml/badge.svg)](https://github.com/light-suzuki/PrimerWorkbench/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/light-suzuki/PrimerWorkbench?sort=semver)](https://github.com/light-suzuki/PrimerWorkbench/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)


Primer3設計、ローカル特異性確認、既存プライマー逆引きに絞ったWindows GUI。 | A focused Windows GUI for Primer3 design, local specificity checks, and existing-primer lookup.

This is a source-level focused distribution of
[Gene Research / Sequence Workbench](https://github.com/light-suzuki/Gene-research).
Unrelated top-level UI panels are removed; this is not the full application with
hidden tabs.

## 新しく設計したペアと手元の既存ペアを調べる / Checking a primer pair in its reference

Primer3で候補を作る場合も、既存のF/R配列から増幅区間を逆引きする場合も、対象のローカルDBで予測産物を確認できます。片方のプライマーが一致していても、もう片方の位置と向きによっては産物を作れません。候補を選ぶときはペアとしての位置・向き・産物長を見てください。

Design candidates with Primer3 or look up an existing F/R pair against a local database. Inspect both binding positions, orientation and product length. A match to one primer alone leaves open whether that pair can produce an amplicon.

## Features / 機能

- Design primer pairs with WSL Primer3
- Check candidates against user-supplied local BLAST databases
- Locate existing primer pairs and predict amplicons

## Requirements / 必要条件

- Windows 10 or 11
- WSL2 Ubuntu
- Node.js 20+ on Windows
- WSL packages: Python 3, `python3-venv`, Primer3 and NCBI BLAST+, and `netcat-openbsd`
- Your own genome/BLAST database where the workflow requires one

Windows版Primer3は使用しません。Primer3を使う機能はWSL版だけをサポートします。

## Install and start / 導入と起動

```powershell
wsl --install -d Ubuntu
wsl -d Ubuntu -- bash -lc "sudo apt update && sudo apt install -y python3 python3-venv ncbi-blast+ primer3 netcat-openbsd"
git clone https://github.com/light-suzuki/PrimerWorkbench.git
cd PrimerWorkbench
.\start_windows.bat
```

The launcher installs exact frontend dependencies with `npm ci`, creates the
backend virtual environment at `~/.sequence_workbench/venvs/bioapi` in WSL,
starts FastAPI on port 8000 and the UI on port 5173, then opens the browser.

初回は依存関係を導入します。backendはWSL、frontendとブラウザはWindowsで動きます。

Stop:

```powershell
.\stop_windows.ps1
```

## Register your own BLAST database / 手持ちDBの登録

Store data outside the cloned repository:

```bash
mkdir -p ~/.sequence_workbench/blast_databases
makeblastdb -in ~/sequence-workbench-data/my_genome.fa -dbtype nucl \
  -out ~/.sequence_workbench/blast_databases/my_genome
```

Reload the app and select `my_genome`. To use another index directory, set
`BLAST_DATABASES_DIR` in `.env.wsl` and restart the backend.

WSLの既定フォルダに索引を作成し、画面を再読み込みします。
別の場所を使う場合は、`.env.wsl` の `BLAST_DATABASES_DIR` に索引のあるフォルダを指定して再起動します。

## Optional paths / 任意設定

```powershell
Copy-Item backend\bioapi\.env.wsl.example backend\bioapi\.env.wsl
```

Use Linux paths in `.env.wsl`. Windows paths such as `C:\data` are rejected.

## Verify / 検証

```powershell
npm --prefix frontend\workbench ci
npm --prefix frontend\workbench run typecheck
npm --prefix frontend\workbench run build
npm --prefix frontend\workbench audit --audit-level=moderate
.\start_windows.bat
Invoke-RestMethod http://127.0.0.1:8000/health
.\stop_windows.ps1
```

## Troubleshooting / トラブルシュート

- Startup logs: `.runtime\backend.error.log`, `proxy.error.log`, and `frontend.error.log`
- Primer3: run `wsl which primer3_core`
- BLAST+: run `wsl which blastn`
- Missing DB: check the WSL index directory and `BLAST_DATABASES_DIR`, then reload the app
- Port conflict: stop the exact process using 5173 or 8000
- Do not install or configure Windows-native Primer3

## Clean removal / 完全削除

Run `stop_windows.ps1`, then delete the clone. The WSL environment in
`~/.sequence_workbench/venvs/bioapi` and local database files may be shared by
other Workbench installations. Check their use and back up research data before
removing any of those files.

No user genome, accession, sequence, private path, credential, or result is
bundled. The app does not delete user data automatically.

## License and contributors

MIT License. See [CONTRIBUTORS.md](CONTRIBUTORS.md) for project and AI-assistance
credits.
