# 星港アトラス HOME

[画面要件](../sky-port-home/key-visual.md)と[承認画像](../sky-port-home/key-visual.png)から組み立てた、1280 × 720のFoundryサンプルです。

- [制作記録](../../docs/sky-port-home-case-study.md)で、ワイヤー、素材の分離、合成の途中経過、出航ボタンの修正を画像で確認できます。
- [ワイヤーフレーム](../../docs/assets/sky-port-home-rebuild-wireframe.svg)では、86箇所の素材配置と47件の文字枠を確認できます。
- [実寸の合成画像](../../docs/assets/sky-port-home-rebuild-assembled.png)は、同梱の[分離PNG 60点](generated-assets/)と実行時テキストを使ったFoundryの出力です。

## サンプルを再現する

このフォルダをFoundryで開くか、リポジトリのルートで以下を実行してください。スナップショットの撮影にはElectronを起動できる環境が必要です。

```sh
npm run validate:project -- examples/sky-port-home-rebuild
npm run structure:preview -- examples/sky-port-home-rebuild --out /tmp/sky-port-home-wireframe.svg
npm run screen:snapshot -- examples/sky-port-home-rebuild --out /tmp/sky-port-home-assembled.png
```

画面仕様は [screen-kv.json](screen-kv.json)、素材と配置は [material-spec.json](material-spec.json)、世界観は [world-preset.json](world-preset.json) にあります。
