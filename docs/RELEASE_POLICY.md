# Release運用

## 権限と変更の分離

コード変更とRelease作業は別です。SemVer上の推奨Versionは判断・報告できますが、ユーザーからReleaseまたはVersion更新の明示指示がない限り、Package version、CHANGELOGのRelease version、tag、GitHub Release、Release asset、VPM index、SHA256を変更しません。Version更新だけの指示を配布公開までの許可と解釈せず、指示された範囲を実行します。文書だけの変更では原則Versionを上げません。

## 公開の流れ

公開には、ユーザーのPCにあるVPM Release Manager（`VPM-Release-Manager`フォルダー。このリポジトリには含みません）を使います。

```text
Package sourceと検証
↓
package.json version / CHANGELOG確定
↓
origin/mainへマージ
↓
VPM Release Managerの事前チェックと公開内容の承認
↓
承認したcommitからVPM用ZIPを生成・検証し、SHA256計算
↓
開発用リポジトリにsource tag、vpm-repositoryにGitHub Release（ZIPを添付）
↓
公開assetを再取得してSHA256照合
↓
vpm-repository/index.json更新・push
```

「一括リリース」は事前チェック以降をまとめて実行します。「ZIP作成のみ」と「事前チェックのみ」は公開しません。

配布の実体は、vpm-repositoryのGitHub Release assetです。開発用リポジトリは非公開のため、そのReleaseを配布に使いません。index.jsonはその実体をVCC / ALCOMへ公開するカタログであり、Release assetより先にURL / hashを確定しません。

## 公開前の準備

- 公開元は、開発用リポジトリのGitHub上のorigin/mainです。ローカルの作業ツリーや未マージのブランチは配布物に入りません。
- origin/mainのpackage.jsonには、次に公開する正式版のVersionを`0.3.0`のような通常のSemVerで設定し、CHANGELOGに同じVersionの節と変更内容を用意します。
- ローカルのvpm-repositoryはmainブランチで、未コミットの変更がなく、origin/mainと一致している必要があります。
- 公開には、PackageのリポジトリとVPMリポジトリの両方に書き込めるGitHub CLIの認証が必要です。

## StableとPreview

| チャンネル | 公開するVersion | GitHub Release |
| --- | --- | --- |
| Stable | package.jsonのVersion（例: `0.3.0`） | 通常Release、Latest |
| Preview | `0.3.0-preview.1`から順に自動採番 | Pre-release、Latestにしない |

vpm-repositoryのRelease tagは、Packageを区別するため`<リポジトリ名>-vX.Y.Z`（例: `vrc-avatar-litekit-plus-v0.3.0`）とします。開発用リポジトリのsource tagは`vX.Y.Z`のままです。

PreviewのVersionは配布ZIP内のpackage.jsonにだけ書き込み、origin/mainのVersionは変更しません。Stableが公開済みのVersionでは、新しいPreviewを公開しません。

## 照合する情報

VPM Release Managerは次を確認し、満たさない場合は停止します。

1. 公開元のcommit、package.json、CHANGELOG、tag / Release、VPM indexのVersionを照合します。
2. ZIP直下にpackage.jsonとPackage内容を置きます。リポジトリ名やPackagesによる1段深い構造を作りません。収録対象は許可したファイルとフォルダーに限り、.git / .github / Library / Temp / ProjectSettings等を除外します。
3. 必要なUnity .metaの不足と、GUIDの不正・重複がないことを確認します。不足時は新しいGUIDを作らず、既存の配布物や履歴から復元します。
4. 公開後に、認証なしでRelease assetをダウンロードし、生成したZIPとSHA256が一致することを確認します。
5. Release asset直リンク、Version、Package名、依存、実hashをindexへ反映します。assetが未存在なら推測のURL / hashを確定値にしません。

公開後は、VCC / ALCOMで追加・取得できることを確認します。明示指示なしに、GitHub Actionsやrelease workflowなど別の公開経路を追加しません。

## 途中で失敗した場合

ログを基に、tag、Release、asset、indexのどこまで完了したかを確認し、未完了分だけを手動で復旧します。公開済みのtagやassetを置き換えません。手動で復旧する場合も、「照合する情報」の条件を満たすことと、公開assetの実バイト列から計算したSHA256を使うことを守ります。

Package metadataの正本は各package.json、配布実体はRelease asset、公開カタログはindexです。[Source of Truth](ECOSYSTEM_ARCHITECTURE.md)を参照してください。

## ZIPの区別と公開済みVersion

GitHub自動生成のSource code ZIPはtagのsource archiveであり、VPM用Release asset ZIPとは別物です。VPMのPackage URLには`https://github.com/Akiiray/vpm-repository/releases/download/<リポジトリ名>-vX.Y.Z/<package-id>-vX.Y.Z.zip`形式のRelease assetを使い、`archive/refs/tags/*.zip`を使いません。

公開済みVersionのRelease assetを差し替えることを標準運用にしません。修正は新Versionとして公開し、新assetとhashを作ります。過去の欠落情報・不整合を見つけても推測で埋めず、実体と履歴を確認して報告し、変更は明示された範囲で行います。
