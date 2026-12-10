# Tiles Reconstruction — Software Preservation Experiment

非公式・個人研究記録 / Unofficial independent research documentation

**本リポジトリはアプリの配布先ではありません。原版APK、再構築APK、復元ソース、専用復元キットは公開しません。**

## 目的

開発が継続されなくなったAndroidアプリを、開発元の意思決定に依存せず、利用者自身の環境で維持できる可能性を検証する。対象は rascarlo の Tiles 2.1.7（`com.rascarlo.quick.settings.tiles`）。元のアプリを置き換えて第三者に提供することや、正規の入手・ライセンス確認を不要にすることを目的としない。

ここでいう「所有」は、著作権の取得ではなく、自分の機器でソフトウェアの利用を継続するための実質的な管理能力を指す。

| 段階 | 意味 | 2026-12-11時点 |
|---|---|---|
| 保存 | APKを保存し再インストールできる | 達成 |
| 再生産 | 自分の環境でAPKをビルドできる | 達成（Phase 9u） |
| 自律保守 | OS変更や不具合に対応し継続利用できる | 未実証 |

## 実験結果

元ソースを入手できない状態から、逆コンパイル結果、対応するライブラリ、元APKのDEX命令を照合してAndroidプロジェクトを再構築した。Androidタブレット上の開発環境でデバッグAPKの生成に成功。Pixel 4aで原版と比較し、画面回転制御と明るさ自動制御について利用者は遜色がないと評価した。全機能の同等性、SDK更新後の動作、長期保守性は未確認。

技術的な設計、解析、修正案、スクリプト作成は主にChatGPTが担当した。人間は目的・制約の決定、端末操作、ビルド、実機検証、採否判断を担当した。完全自動の開発ではない。

詳しくは [実験記録](EXPERIMENT.md) と [公開方針・注意事項](PUBLICATION_POLICY.md) を参照。

## 権利・注意事項

本研究は原開発者・権利者と無関係の非公式な活動であり、承認・提携・公式後継版を意味しない。原アプリ及び第三者ライブラリの権利・ライセンスはそれぞれの権利者に帰属する。原アプリ全体の再配布許諾は確認できていない。本リポジトリは原アプリを利用・改変・再配布する許諾を与えない。購入・認証・ライセンス確認・技術的保護手段を回避するコードや手順は公開対象外とする。権利に関する指摘はGitHub Issues等で連絡されたい（非公開情報や鍵は投稿しないこと）。

## English summary

This is an independent documentation project investigating software preservation and user-controlled maintenance of Tiles 2.1.7 by rascarlo. It is not an app distribution, an official continuation, or a licensing bypass project. No original or rebuilt APK, decompiled source, reconstructed project, original assets, or app-specific reconstruction kit is distributed here.

The experiment distinguishes preservation, reproducible local builds, and independent maintenance. A local debug build was produced at Phase 9u, and two features (orientation control and adaptive brightness) were reported comparable to the original on a Pixel 4a. Full equivalence and adaptation to newer Android API levels remain unverified. ChatGPT led technical analysis and patch preparation; the human operator set the goals, performed device operations and evaluated results. This was not autonomous development.

All rights in the original application and third-party components remain with their respective holders. No permission to use, modify, or redistribute the original application is granted by this repository. The license and redistribution permission for the complete original application have not been verified. No affiliation or endorsement is implied. See [publication policy](PUBLICATION_POLICY.md) for details.
