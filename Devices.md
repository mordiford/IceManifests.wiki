動作報告はTwitterやメールでください。

## 既知の問題点

- AICP特有のものは特になし

### 修正されたもの

- ~~**4G+** 接続時のアンテナピクトの表示が **G** 表示(G一文字)ですが仕様です(**AICP側**)~~
    - **1/6 [AICPにて修正](https://github.com/AICP/frameworks_base/commit/48fb88e043ad2ad5b9fd14733fa35011701f2eb1)**、設定に応じて4G+/LTE+表示が可能になりました
- ~~ステータスバー上のバッテリアイコンは **縦向き** か **テキスト** 以外使用不能なのは仕様です(CM側の問題)~~
    - **12/3 [CM側で修正された](https://github.com/CyanogenMod/android_frameworks_base/commit/26d3f0b1ab0c54293d89495d79e1f75065ba9f81)ので適用**
- ~~OnePlus機: 「ジェスチャー」と「追加のボタン設定」でスイッチ色がPixelの青でなく旧来の緑になっているのは仕様です~~
    - **11/21 [mordifordで修正](https://github.com/mordiford/device_oppo_common/commit/8605fb86240433f37c7b9f5c5de25e16b0b92811)**
    - 12/22- Yukarifyしてます

## ダウンロード

### OnePlus 3/3T (`oneplus3`)

- [Google Drive](https://drive.google.com/drive/folders/0ByoQOmqDxjD7bXlOX0NSU1VaMVU)
- OP3は持ってるのでだいたい手元でテストされてます
- **OnePlus 3Tにも対応**した**Unified**ビルドです
- kazari-op3-kernel v3.x あります
    - みんな大好きalucardもばっちりです
    - KernelAdiutorとかは各自で入れてね
    - ~~OP3Tの場合クロック下がるのはそのうちなんとか~~
        - [修正されました](https://github.com/mordiford/kazari-op3-kernel/pull/1)。thanks: @AndroPlus-org

#### 推奨要件（手元で確認済）: 1/15以前

| Device | OxygenOS | TWRP |
|:-------|:---------|:-----|
| OnePlus 3 | [OxygenOS Open Beta 6](http://downloads.oneplus.net/oneplus-3/oneplus_3_oxygenos_openbeta_6/) | [twrp-3.0.2-1-28-oneplus3.img](http://forum.xda-developers.com/devdb/project/dl/?id=21835) |
| OnePlus 3T | - (情報提供求む) | [Official TWRP](http://forum.xda-developers.com/oneplus-3t/development/recovery-twrp-oneplus-3t-t3507308)

#### 推奨要件: testing

- ちょっとまってて

### Xiaomi Mi 5 (`gemini`)

- [Google Drive](https://drive.google.com/drive/folders/0ByoQOmqDxjD7cVEyVThjS3RrVzg)
- 持ってないので人柱上等な方向け
- nanami-mi5-kernel v3.x あります
    - OP3と同じS820なのですんなりalucard入りました
    - KernelAdiutorとかは各自で

### Kindle Fire HDX 8.9 (`apollo`)

- 画面の回転が死んでます
- わたししか使ってるのいなくない？（要望があれば公開します）