# Game Screen Foundry ユーザーガイド

Game Screen Foundry でゲーム画面を組み立て、素材や文字を調整し、ゲーム実装へ渡すためのガイドです。

## 完成例を見る

![星港アトラスのHOME画面。空港の背景にプロフィール、任務、イベント、ボタンを配置](assets/sky-port-home-rebuild-assembled.png)

[星港アトラスの制作記録](sky-port-home-case-study.md)で、要件、一枚絵、ワイヤー、素材、合成の各段階と、出航ボタンの修正前後を確認できます。[サンプルフォルダ](../examples/sky-port-home-rebuild/)には仕様、分離素材、再現手順があります。

## 画面を作る

| やりたいこと | 手順 |
| --- | --- |
| デモで基本操作を試す | [デモを起動する](../README.md#同梱デモを試す--try-the-bundled-demo) |
| 自分のゲーム画面を作る | [プロジェクトを作成する](project-workflow.md#project-cli)、[画面を追加して組み立てる](project-workflow.md#multi-screen-production-flow) |
| AIに制作を任せる、またはアプリで仕上げる | [作業モードを選ぶ](project-workflow.md#app-guided--autonomous--hybrid)、[同梱スキルを導入する](../README.md#ai-導入--ai-adoption) |
| 素材や合成結果の品質を確認する | [品質チェックの観点](quality-rubric.md)、[リリース前チェック](release-checklist.md) |
| 配色、カード・リスト、運用に強い画面を設計する | [ゲームUIの設計パターンと参考記事](../skills/game-screen-foundry/references/game-ui-design-patterns.md) |
| JSONの項目を調べる | [画面契約とスキーマ](schema.md) |

## 装飾付きボタンに文字を載せる

![四隅、左の紋章、下辺に飾りがあるボタンで、文字余白20%、10%、4%を比較](assets/button-text-margin-comparison.png)

点線は装飾を避けて決めた文字領域です。20%では上下・左右の各辺に10%ずつ残します。4%では各辺2%まで詰めるので、同じ文言をより大きく表示できます。[文字枠の調整と確認手順](project-workflow.md#装飾付きボタンの文字余白)に沿って、ラベルの長さや飾りとの距離を確認してください。
