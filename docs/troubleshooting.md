# トラブルシューティング

実際に出たエラーと直し方。新しいエラーで詰まったら、下に追記する。

書き方：**エラーの原文 → 原因 → 直し方**

---

## `warning: in the working copy of '...', CRLF will be replaced by LF`

- **原因**：PowerShell や Windows のエディタは、改行を CRLF で書く。`.gitattributes` の `eol=lf` 設定が働いて、LF に変換すると知らせているだけ
- **直し方**：対応不要。設定が効いている証拠

## `remote: Permission to 〇〇/リポジトリ.git denied to △△` / `error: 403`

- **原因**：PC に保存されている GitHub のログイン情報（△△）が、そのリポジトリへの書き込み権限を持っていない。GitHub のアカウントを複数持っているときに起きやすい
- **確認**：`git credential-manager github list` で、保存されているアカウントの一覧を見る
- **直し方**：URL の中で、使うアカウントを指定する

```powershell
git remote set-url origin https://（使うアカウント）@github.com/（持ち主）/（リポジトリ）.git
git push -u origin main
```

ブラウザが開いたら、指定したアカウントでログインする。

## `fatal: not a git repository (or any of the parent directories): .git`

- **原因**：Git で管理していないフォルダ（例：練習用の `C:\Users\kyous\practice\phase1`）で Git のコマンドを打った
- **直し方**：リポジトリのフォルダに移動してから打ち直す。ターミナルの先頭 `PS C:\...>` で、今いる場所を確かめる癖をつける

```powershell
cd C:\Users\kyous\meiji-novel-circle-site
```

## `このシステムではスクリプトの実行が無効になっているため…`（pnpm などを実行したとき）

- **原因**：Windows の初期設定で、PowerShell のスクリプトの実行が止められている
- **直し方**：次のコマンドを1回だけ実行する

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```
