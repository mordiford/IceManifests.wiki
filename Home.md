# AICP-n-12.1-mordiford

日本語で書いていくぞ

![](https://avatars3.githubusercontent.com/u/5502699?v=3&s=200)

- **UNOFFICIALです**
- `android-7.1.1_r9`
    - セキュリティパッチレベル: `2016-01-05` (最新)
- 一部機種のkernelのみ: UBERTCによる最適化
    - `gcc version 4.9.4 20160401 (UBERTC-4.9.4)`
- 削ぎ落とされた無駄のないmanifest (以下に挙げる一部のアプリが含まれていません)
    - apps/
        - AudioFX
            - 個人的にViPER4Android使ってるので
        - Calendar
            - Googleカレンダーとか使うでしょどうせ
        - Eleven
            - お好みの音楽プレイヤーあるでしょ皆さん
            - わたしは [Shuttle+](https://play.google.com/store/apps/details?id=com.simplecity.amp_pro) とか
        - Gello
            - ~~これいる？~~
        - AICP_OTA
            - 公式以外想定されてないのでもう最初から外した
                - OFFICIALじゃないとビルドされないようになってるけどね…
- AICP本家に取り込まれる前の翻訳テスト版。それとﾕｯｶﾘｰﾝ。
    - [frameworks_base](https://github.com/mordiford/frameworks_base)
    - [packages_apps_AicpExtras](https://github.com/mordiford/packages_apps_AicpExtras)
    - [packages_apps_CMParts](https://github.com/mordiford/packages_apps_CMParts)
    - [packages_apps_Settings](https://github.com/mordiford/packages_apps_Settings)
- ＼ﾕｯｶﾘｰﾝ／
    - y4aのカラーコード使ってゆかりさんカラーになりました。
    - ![](https://pbs.twimg.com/media/C0S4mlaUAAAd94W.jpg:small) ![](https://pbs.twimg.com/media/C0S4nHkUUAAOI_x.jpg:small)
- MagiskがAICP本家に入りましたがrevertしています
    - 入れたいなら各自で入れてくれ、わたしは使わないぞというスタンスです
    - SafetyNetなにそれおいしいの？
    - SuperSU(System-Mode)派なので…
    - というかkernelに手を入れてる機種が多いのでsystemless rootの保証はできません

## 更新履歴

- `設定` → `AICP Extra` → `更新履歴` でビルド時点での更新履歴が出ますのでご活用ください

## インストール方法

### 初回のクリーンインストール、所謂 Clean Flash

1. ファームウェアを推奨されているバージョンに揃える
    - ここ合ってないとインストールできないこと多いです
2. 最新のTWRPを焼く
    - [https://twrp.me/Devices/](https://twrp.me/Devices/) から見つけるかxdaとかで探しましょう
3. 必要に応じてバックアップを取る
    - もしものための。
4. `/system`, `/data`, `/cache`, `Dalvik/ART Cache` を Wipe する
    - 内部ストレージとmicroSD以外がまっさらになります
5. ROMを焼く
6. GAppsを焼く
    - 個人的にはOpenGAppsのnanoかpicoあたりが推奨
7. その他を焼く
    - カスタムカーネルなりSuperSUなり[Koruri-Installer](https://androplus.org/Entry/3501/)なり
8. 再起動
    - 正常に起動できなかったらつらい
9. Enjoy.

### 更新時の上書きインストール、所謂 Dirty Flash

1. 必要に応じてバックアップを取る
    - もしものための。
2. ROMを焼く
3. GAppsを焼く
    - アップデート時はいるとかいらないとか言われるけどわたしは焼く派
4. その他を焼く
    - カスタムカーネルなりSuperSUなりKoruri-Installerなり
5. `Dalvik/ART Cache` を Wipe する
    - だいじ
6. 再起動
    - 正常に起動できなかったらつらい
7. Enjoy.

## ダウンロード

- [Devices](https://github.com/mordiford/IceManifests/wiki/Devices) を参照のこと。
- 追加・廃止はリリースごとにTwitterでの需要を見て判断します。
- 廃止はアナウンスしたあとでも必要があれば覆せるので要望と動作報告は投げて欲しいです
    - Google Driveでダウンロード数見れないのでユーザ数把握してません

## サポート

- 自己責任の下で使用すること、一切の保証はしない
    - 持ってない機種向けが大半なので
- **動作/不具合報告ください**
- 修正対応は場合による
- 不具合は(できれば)gistかpastebinあたりにログ貼ってきて
- 基本Twitter、メールは返信遅め
- 機能追加はやる気次第で
- ターゲットの追加予定は https://github.com/mordiford/IceManifests/projects/1 で

## サンクス（敬称略）

### ソースコード

- [AICP](https://github.com/AICP)
- [LineageOS](https://github.com/LineageOS)
- [UBER ToolChain](https://bitbucket.org/UBERTC/)
- 以上に対する貢献者と各デバイス向けリポジトリの貢献者各位

### 翻訳協力

- [Transifex/AICP-ja team](https://www.transifex.com/lindwurm/aicp-ja/)
    - Izumi Inami / [@droidfivex](https://github.com/droidfivex)
    - Sarisia / [@a1ces](https://github.com/a1ces)
    - hanpen / [@hanpen914](https://github.com/hnpn914)
    - AndroPlus / [@AndroPlus-org](https://github.com/AndroPlus-org)

### 機材提供

- SHIMADA Hirofumi / [@dejiko](https://github.com/dejiko)
- [SAKURA Internet Inc.](https://www.sakura.ad.jp/) / [@sakura-internet](https://github.com/sakura-internet)

## Author

### lindwurm / ほた

- Web: https://maud.io
    - Wishlistのリンクあり
- Twitter: https://twitter.com/lindwurm
    - たぶん窓口。日本語でおｋ
- GitHub: https://github.com/lindwurm
    - org: https://github.com/mordiford
        - こっちがAndroid方面の拠点
- xda: http://forum.xda-developers.com/member.php?u=6024671
    - 頻度低め
- 寄付: GitHubのプロフィールに書いてるメールアドレス宛にAmazonギフト券とか頂けると今後も活動を継続していく支えになります