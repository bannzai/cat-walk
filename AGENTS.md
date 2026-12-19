# Cat Walk

猫がデスクトップ (画面) の上を散歩する macOS / iOS / watchOS の SwiftUI アプリ。

@documents/PROJECT.md

## Xcode プロジェクト構成の変更

`CatWalk.xcodeproj` を唯一の正とする。XcodeGen と `project.yml` は使わず、`xcodegen generate` を実行しない (理由: `documents/adr/0002-manage-xcode-project-directly.md`)。

- 変更は Xcode の GUI か、`project.pbxproj` / `xcshareddata/xcschemes/*.xcscheme` の直接編集で行う
- 機械検査: `bash ~/.agents/skills/create-new-app/scripts/check-setup.sh --root .` の `xcode-project-source` 項目

## 検証方法

ビルド・テスト・Simulator をどのマシンで動かすかは、下の macOS アプリの決まりを除き、このリポジトリでは決めず、ユーザー設定 (`~/.claude/CLAUDE.md` と、verify skill `~/.claude/skills/verify/SKILL.md` の「実行場所の判定」、ios-simulator skill `~/.claude/skills/ios-simulator/SKILL.md` の Phase 1、macos-simtunnel skill `~/.claude/skills/macos-simtunnel/SKILL.md` の Phase 1) に従う。下は、このリポジトリに固有の入口と、macOS アプリの決まりだけを書く。

- macOS アプリのビルド・ユニットテスト・動作確認 (`make build-macos`・`make test`・`make`・`scripts/generate_screenshots/generate.sh` の書き出し) は、この Mac で実行しない (xcodebuild を呼ばず画像を検査するだけの `generate.sh --check-only` は含めない)。owner の知らない macOS アプリのビルド・実行を作業用の Mac で走らせないため (owner の指示。castle の ADR 0154、ユーザー設定の macos-simtunnel skill の Phase 1)。iOS と watchOS はこの決まりに含めない
- CI でビルドとユニットテストを確かめる時: push して `.github/workflows/ci.yml` の結果で確認する (`gh pr checks <PR番号> --watch`、失敗は `gh run view <run ID> --log-failed`)。ログを読む時は全文を warning / error で検査する (`tail` で切り詰めた判定をしない)
- simtunnel (GitHub Actions の macOS runner 上のリモート iOS Simulator) を使う時: 検証対象のブランチを push してから `SIMTUNNEL_REPO=bannzai/cat-walk ~/ghq/github.com/bannzai/simtunnel/local/simtunnel up <セッション名> --ref <ブランチ> --wait` で起動する。caller workflow は `.github/workflows/simulator-session.yml`、セッション名は `cat-walk-<worktree 名>`。操作・スクリーンショットは `/ios-simulator` skill の `scripts/ios-wda.sh --session <セッション名>` で行う。確認が終わったら `SIMTUNNEL_REPO=bannzai/cat-walk ~/ghq/github.com/bannzai/simtunnel/local/simtunnel down <セッション名>` で閉じる (macOS runner の並列上限を CI と共有するため放置しない)
- `/macos-simtunnel` skill (GitHub Actions の macOS runner 上の macOS アプリ) を使う時: caller workflow は `.github/workflows/macos-app-session.yml` (`SIMTUNNEL_WORKFLOW=macos-app-session.yml`)。WDA の screenshot で確認し、透明オーバーレイの猫が runner の screenshot に写ることを確認の基準にする
  - macOS target の Debug 構成は ad-hoc 署名 (`CODE_SIGN_IDENTITY = "-"`) のため、証明書の無い runner でもビルドできる。Release は自動署名のまま
- watchOS の動作確認: simtunnel は watchOS simulator を扱わない。実機・simulator での見た目を確かめられない時は、「ユーザー作業の一覧」issue の確認のセクションへ回す (`~/.claude/documents/rules/defer-manual-verification-to-release.md`)
- 引数なしの `make` は `macos` (Release ビルドを `/Applications/CatWalk.app` へ配置) で、人が手元で試す時の入口

<!-- ai-review-config begin -->
<!--
このブロックは自動生成です。直接編集せず、テンプレートを更新してから再生成してください。
内容は AI コードレビュー時の挙動指示であり、コードベース自体への規約ではありません。
-->

## レビュー時の応答スタイル

- 応答は日本語で行う

## レビュー範囲外

以下は自動レビューで指摘しない (別の検出経路があるため):

- コンパイルエラー・型エラー (ローカル/CI のビルドで検出される)
- Lint/フォーマット違反 (リンター・フォーマッターで検出される)
<!-- ai-review-config end -->
