## 既知の問題点

- AICP特有のものは特になし

## 修正されたもの

### **4G+** 接続時のアンテナピクトの表示が **G** 表示(G一文字) - **AICP側**

- **1/6 [AICPにて修正](https://github.com/AICP/frameworks_base/commit/48fb88e043ad2ad5b9fd14733fa35011701f2eb1)**、設定に応じて4G+/LTE+表示が可能になりました

### ステータスバー上のバッテリアイコンは **縦向き** か **テキスト** 以外使用不能 - CM側

- **12/3 [CM側で修正された](https://github.com/CyanogenMod/android_frameworks_base/commit/26d3f0b1ab0c54293d89495d79e1f75065ba9f81)ので適用**

### OnePlus機: 「ジェスチャー」と「追加のボタン設定」でスイッチ色がPixelの青でなく旧来の緑になっている

- **11/21 [mordifordで修正](https://github.com/mordiford/device_oppo_common/commit/8605fb86240433f37c7b9f5c5de25e16b0b92811)**
- 12/22- Yukarifyしてます