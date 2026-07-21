# ハンズオン手順：コミット・プッシュ・プルリクエスト・マージ・プルを体験しよう

対象リポジトリ：`https://github.com/hurricanemino730-crypto/Learning_Github.git`

このリポジトリの `members.md` に自分の自己紹介を1行追加して、GitHub上でマージするまでを体験します。
ターミナル（コマンドライン）を使います。

---

## Step 0. リポジトリを手元にコピーする（clone）

初回だけ実行します。すでにcloneしてある人はStep 1へ進んでください。

```bash
git clone https://github.com/hurricanemino730-crypto/Learning_Github.git
cd Learning_Github
```

**何が起きた？**
GitHub上にあるリポジトリの全履歴が、自分のパソコンにまるごとコピーされました。

---

## Step 1. 自分専用の作業ブランチを作る

mainブランチを直接編集せず、自分の作業スペース（ブランチ）を作ってから作業するのがGitHubの基本ルールです。

```bash
git checkout -b add-member-yourname
```

`yourname` の部分は自分の名前やニックネームに置き換えてください（例：`add-member-taro`）。

---

## Step 2. ファイルを編集する

`members.md` をエディタで開き、一番下に自己紹介を1行追加して保存します。

```
- 田中花子：マーケティングを学んでいます。よろしくお願いします！
```

---

## Step 3. コミット（commit）＝変更を記録する

まず、何が変わったか確認します。

```bash
git status
git diff
```

変更をコミット対象に追加し（ステージング）、記録します。

```bash
git add members.md
git commit -m "自己紹介を追加"
```

**コミットとは？**
「この時点のファイルの状態」に、メッセージ付きでラベルを貼って保存するイメージです。
`git log` で今までのコミット履歴を確認できます。

```bash
git log --oneline
```

---

## Step 4. プッシュ（push）＝GitHubに送る

今の段階では、コミットは自分のパソコンの中にしかありません。GitHub（クラウド）に送ります。

```bash
git push origin add-member-yourname
```

**プッシュとは？**
自分のPC内の変更履歴を、GitHub上のリポジトリに反映させる操作です。
まだmainブランチには入っていません。自分のブランチがGitHub上にできただけの状態です。

---

## Step 5. プルリクエスト（Pull Request / PR）を作る

1. GitHubでリポジトリのページを開く：
   `https://github.com/hurricanemino730-crypto/Learning_Github`
2. 「Compare & pull request」ボタンをクリック（プッシュ直後だと自動で表示されます）
3. タイトルに「〇〇の自己紹介を追加」のように入力
4. 「Create pull request」をクリック

**プルリクエストとは？**
「自分のブランチの変更を、mainブランチに取り込んでください」とレビューをお願いする仕組みです。
チーム開発では、他の人がコードを確認（レビュー）してからマージするのが一般的です。

---

## Step 6. マージ（merge）＝本流に取り込む

1. Pull Requestのページで内容を確認する
2. 「Merge pull request」ボタンをクリック
3. 「Confirm merge」をクリック

**マージとは？**
プルリクエストで提案された変更を、実際にmainブランチに取り込む操作です。
これで `members.md` の変更がmainブランチに反映されました。

---

## Step 7. プル（pull）＝最新の状態を取り込む

マージされた最新のmainブランチの内容を、自分のパソコンにも反映させます。

```bash
git checkout main
git pull origin main
```

**プルとは？**
GitHub上の最新の変更を、自分のパソコンに取り込む操作です。
特に複数人で作業しているときは、作業前にこまめに `pull` することでコンフリクト（内容の衝突）を防げます。

---

## まとめ：一連の流れ

```
git clone          … リポジトリをコピー（最初だけ）
git checkout -b     … 作業用ブランチを作成
（ファイルを編集）
git add / commit    … 変更を記録（コミット）
git push             … GitHubに送る（プッシュ）
（GitHub上でPull Request作成）
（GitHub上でマージ）
git pull             … 最新の状態を取り込む（プル）
```

これが、実際の現場でも使われる基本的なチーム開発の1サイクルです。
何度も繰り返して体に覚えさせましょう！

---

## つまずきやすいポイント Q&A

**Q. `git push` したのにGitHubのmainに反映されない**
A. 正常です。プッシュしただけではmainには入りません。Pull Requestを作成してマージするまでmainは変わりません。

**Q. コミットメッセージは何を書けばいい？**
A. 「何をしたか」が一目で分かる短い一言でOKです（例：「自己紹介を追加」「誤字を修正」）。

**Q. プルリクエストとマージの違いは？**
A. プルリクエスト＝「取り込んでください」というお願い。マージ＝実際に取り込む操作。プルリクエストを作っただけではmainは変わりません。

**Q. pushする前にpullは必要？**
A. 他の人と同じブランチで作業している場合は、pushする前にpullしてコンフリクトを防ぐのが基本です。今回は各自別ブランチなので必須ではありません。
