リリース時にどのようにブランチとタグの運用を説明します。
**以下は例です**

1. リリースブランチを作成します: `release/1.10`.
2. VS Code is functionally and smoke tested with a build from that branch.
3. Any critical issues should have fixed delivered to both `master` and `release/1.10` and properly verified with step 2.
4. 致命的なIssueがない場合、リリースタグ`1.10.0` が作られます。
5. `1.10.0`タグによってKAMONOHASHIがリリースされます
6. `release / 1.10`ブランチのコミットで、それ以降のリカバリビルドは パッチバージョンは` 1.10.1`、 `1.10.2`などとなります。