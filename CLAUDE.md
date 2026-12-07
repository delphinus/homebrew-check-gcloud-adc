# CLAUDE.md

## リリース手順

リリースは CI (GitHub Actions) で完結する。ローカルからリリースしない。

1. コミットは [Conventional Commits](https://www.conventionalcommits.org/) で書く (`feat:` / `fix:` など)。`.github/workflows/commit-messages.yml` で確かめている。
2. main に入ると、release-please (`.github/workflows/release-please.yml`) が次のバージョンと `CHANGELOG.md` を書いたリリース PR を開いたままにする。
3. リリース PR をマージすると、release-please がタグと GitHub Release を作る。
4. そのタグで `.github/workflows/release.yml` が以下を自動実行する:
   - ユニバーサルバイナリのビルド
   - テスト
   - GitHub Release への tarball の添付
   - Homebrew Formula の更新 & main への push

### 禁止事項

- ローカルから `gh release create` / `gh release upload` を実行しない
- タグを手で打たない (release-please が打つ)
- `make build-universal` はローカルテスト用。リリースバイナリは CI が作る
