# 導入手順

コマンドは macOS・Linux・Windows（Git Bash）共通、導入先の直下で実行

## 新規導入

1. 雛形を写す、`AGENTS.md.example` は `AGENTS.md` として配置、既存があれば末尾へ追記

   ```sh
   template="<agentic のパス>"
   if [ -e docs/dev ]; then
     echo "既存あり、移行の手順へ"
   else
     mkdir -p docs
     cp -R "$template/docs/dev" docs/
     if [ -e AGENTS.md ]; then echo >> AGENTS.md; fi
     cat "$template/AGENTS.md.example" >> AGENTS.md
   fi
   ```

2. `docs/dev/` と `.work/` を公開しない場合は、`.gitignore.example` の行を `.gitignore` へ追記
3. `AGENTS.md` の内容が既存の規約と重複・矛盾しないかを確認
4. 導入分をコミットし、`docs/dev/status.md` の再開メモを記入

- `AGENTS.md` を読まないツールでは、そのツールの指示ファイルから参照
- 運用ルールを公開したくない場合は、`AGENTS.md` へ追記せず `docs/dev/README.md` に置き、開始時に読ませる
- 見た目を扱うプロジェクトでは「skill の導入」も実施

## 既存リポジトリからの移行

エージェントに任せる場合も、この順で実施

1. 進行中の作業が一区切りしてから、変更をコミットし、移行用のブランチを作成
   - git 管理外の旧文書は履歴が無いため、リポジトリの外へバックアップ
2. 旧文書（進捗・タスク・引き継ぎ・判断記録）を洗い出し、旧番号の最大値を種類ごとに記録
3. 既存の `docs/dev/` の名前を変更

   ```sh
   move() {
     if [ ! -e "$1" ]; then return 0; fi
     if git ls-files --error-unmatch "$1" >/dev/null 2>&1; then git mv "$1" "$2"; else mv "$1" "$2"; fi
   }
   move docs/dev docs/dev-old
   ```

4. 新規導入の手順1から3を実施
5. 旧文書を `docs/dev/archive/legacy-日付/` へ移動、元の場所に写しや転送用の文書を残さない（手順3と同じ端末で実行、`for` の対象は手順2の結果に変更）

   ```sh
   legacy="docs/dev/archive/legacy-$(date +%F)"
   mkdir -p "$legacy"
   for path in docs/dev-old TODO.md; do
     move "$path" "$legacy/"
   done
   ```

   `docs/dev/` を公開しない場合は、コミット前に追跡から除外

   ```sh
   git rm -r -q --cached --ignore-unmatch docs/dev
   ```

6. 今も使う内容だけを新しい雛形へ転記
   - 環境手順など、今も使う固有の文書は `docs/dev/` へ戻す
   - 未完了のタスクは起票し、旧番号を併記、完了済みは転記しない
   - 未決の判断は判断票を起票
   - 好みは、発言の原文が残っているものだけ原簿へ追記して参照、無ければ「仮」
   - `ADR-0001` 形式の設計判断は、番号を変えずに `decisions.md` へ移動
7. 旧番号は凍結し、続きから採番
   - 同じ形式の旧番号があるファイルは、冒頭のコメントに「凍結: 57 まで」と記載し、次は 58 から
   - 旧番号の付け直しと再利用は禁止
8. 既存の `AGENTS.md` と、他の文書に散らばった規約を整理し、重複と古い決まりを除いて `AGENTS.md` を作り直す
9. 旧パスへの参照を検索し、`AGENTS.md`・README・CI の記載を更新
10. 新規導入の手順4を実施

- 既存の `.work/` のフォルダは動かさず、新しいタスクから新形式を適用（worktree のパスが切れるため）

## skill の導入

`vision-inspection` は特定のプロジェクトに依存しないため、グローバルに一度だけ導入

```sh
template="<agentic のパス>"
skills="$HOME/.agents/skills"
if [ -e "$skills/vision-inspection" ]; then
  echo "導入済み"
else
  mkdir -p "$skills"
  cp -R "$template/skills/vision-inspection" "$skills/"
fi
```

- 置き場所は使うツールに合わせて変更、OpenCode は `~/.agents/skills` と `~/.config/opencode/skills`、Claude Code は `~/.claude/skills`

## 公開しない場合の注意

- `.gitignore` へ追記しても、過去のコミットには内容が残る
- 除外したファイルは `git clean -x` で消え、clone にも含まれないため、別途バックアップが必要
- `git worktree` 側には写らないため、サブエージェントへは絶対パスで指定
