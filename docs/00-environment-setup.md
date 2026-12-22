# フェーズ0：開発環境の準備

対象：Windows ＋ VS Code。コマンドはすべて VS Code のターミナル（PowerShell、`` Ctrl + ` `` で開く）で打つ。

- **A**：後任が、このリポジトリで開発を始めるときの手順
- **B**：最初にリポジトリを作ったときの記録（2026-12）

---

## A. 後任向け：開発を始める手順

### 1. Node.js（最新の LTS 版）

```powershell
winget install OpenJS.NodeJS.LTS
```

VS Code を一度完全に閉じて開き直してから、`node -v` でバージョンを確認する。

> Node.js：JavaScript を PC 上で動かすための環境。Next.js の開発サーバーとビルドは、この上で動く。

### 2. pnpm

```powershell
npm install -g pnpm
pnpm -v
```

Node 25 以降には corepack が付いてこないため、`corepack enable` ではなく npm で入れる。

> pnpm：ライブラリを取ってくる道具。npm よりディスクの使用量が少なく、`package.json` に書いていないライブラリを誤って使うミスも防げる。npm は pnpm を入れるときにしか使わない。

### 3. VS Code の拡張機能

```powershell
code --install-extension biomejs.biome
code --install-extension bradlc.vscode-tailwindcss
code --install-extension MS-CEINTL.vscode-language-pack-ja
code --install-extension ms-vscode.live-server
```

| 拡張機能 | 役割 |
|---|---|
| Biome | コードの整形と、間違いの指摘 |
| Tailwind CSS IntelliSense | Tailwind のクラス名を補完する |
| Japanese Language Pack | VS Code のメニューを日本語にする |
| Live Preview | HTML を保存すると、ブラウザの表示が自動で更新される（フェーズ1で使う） |

### 4. Git の設定

```powershell
git config --global user.name "GitHubのユーザー名"
git config --global user.email "〜@users.noreply.github.com"
git config --global init.defaultBranch main
```

- public リポジトリでは、コミットに付くメールアドレスが誰にでも見える。GitHub の Settings → Emails に表示される noreply アドレスを使う
- 設定は `git config --global --list` で確認できる

### 5. リポジトリを手元に持ってくる

```powershell
cd C:\Users\（自分のユーザー名）
git clone https://github.com/（持ち主）/meiji-novelgame.git
cd meiji-novelgame
code .
```

最初の push でブラウザが開いたら、**リポジトリに書き込み権限のあるアカウント**でログインする。

---

## B. 最初にリポジトリを作ったときの記録

### リポジトリの設定

- 場所：`https://github.com/CacaoAst/meiji-novelgame`（個人アカウント）。引き継ぐときは Settings →「Transfer ownership」で移す
- 公開範囲：**Public**。ログインも DB もなく、秘密情報を持たない。また Vercel の無料プランと、つなぎやすいため
- GitHub で作るときは README・.gitignore・license を**すべてチェックせず**、空のリポジトリにした

### 既存のフォルダを GitHub につないだ手順

```powershell
git init
"*.pdf" | Out-File -Encoding utf8 .gitignore            # 参考資料の PDF は公開しない
"* text=auto eol=lf" | Out-File -Encoding utf8 .gitattributes   # 改行を LF に統一する
git status                                               # PDF が出ていないことを確認する
git add .
git commit -m "ロードマップと初期設定を追加"
git remote add origin https://github.com/CacaoAst/meiji-novelgame.git
git push -u origin main
```

> `.gitattributes`：Windows（CRLF）と Mac（LF）では改行コードが違う。この設定で、リポジトリ内の改行を LF に統一し、OS が違っても差分が荒れないようにする。

---

## C. 毎回の作業の流れ（ブランチ → PR → マージ）

```
main ──●────────────────●──   ← 本番用。直接は変更しない
        \              /
         ●── 変更 ──●        ← 作業用ブランチ
```

```powershell
git switch -c docs/readme         # 1. ブランチを作って切り替える（種類/内容 で名前を付ける）
# 2. ファイルを編集して保存する
git status                        # 3. 変更されたファイルを見る
git diff                          #    どこが変わったかを見る（q で閉じる）
git add README.md
git commit -m "READMEにサイトの説明を追加"
git push -u origin docs/readme    # 4. -u はそのブランチで最初の1回だけ付ける
```

5. GitHub で「Compare & pull request」を押す → `base: main ← compare: 作業ブランチ` を確認 → Create pull request
6. 「Files changed」で差分を見直す → Merge pull request → Confirm merge → Delete branch
7. 手元を最新にする

```powershell
git switch main
git pull
git branch -d docs/readme
git fetch --prune                 # GitHub 側で消したブランチの情報を手元からも消す
```

ブランチ名の種類：`feat/`（機能）、`fix/`（修正）、`docs/`（文書）、`style/`（見た目）

- `git commit --amend` は直前のコミットを作り直すコマンド。**push する前にだけ**使う
