# CaringFailures

トラウマ級の見た目をした化け物に、**逃げるのではなく自ら近づいてお世話をする**3Dサバイバルホラー。

[<img width="450" alt="CaringFailures プレイ動画" src="https://img.youtube.com/vi/rKZcAX_y5iw/maxresdefault.jpg" />](https://youtu.be/rKZcAX_y5iw)

※画像をクリックするとYouTubeでプレイ動画（約2分20秒）が再生されます。

| 開発期間 | 人数 | 状況 | 使用技術 |
| --- | --- | --- | --- |
| 約2か月半 | 1人（全工程） | β版（1周プレイ可能） | Unity 6000.4.5f1 / C# / UniTask / DOTween / Blender |

## 遊び方

[Releases](https://github.com/Shuto0577/CaringFailures/releases) から zip をダウンロードし、展開してから `CaringFailures.exe` を起動してください。

- 動作環境：Windows のみ
- 起動時に「Windows によって PC が保護されました」と表示された場合は、「詳細情報」→「実行」を押してください（署名のない個人制作のアプリのため表示されます）。
- β版のため、一部の機能や演出が未完成です。

| 操作 | キー |
| --- | --- |
| 移動 / ダッシュ | WASD / Shift |
| 視点移動 | マウス |
| 使用 | 左クリック |
| インタラクト / 拾う / 落とす | F / R / G |
| インベントリの選択切り替え | Q / E |
| 資料を見る | Tab |
| ポーズ | Esc |

※キーの割り当ては設定で変更できます。

## 見てほしいポイント

**1. 自分で描いた2Dデザインを、自分で3Dモデルにした**
前作『SquareDeviant』の異形種デザインを、三面図からモデリング、リギング、UV、テクスチャまで一人で制作しました。
→ 制作工程とモデリングで得た知見：[Modeling.md](Modeling.md)

| 元の2Dデザイン | 3Dモデル |
| --- | --- |
| <img width="200" alt="StillHuman1" src="https://github.com/user-attachments/assets/f77025c7-e922-4343-a033-ef37392942e3" /> | <img width="400" height="250" alt="StillHuman_Model" src="https://github.com/user-attachments/assets/e32fa554-4e79-46f5-9774-5ff382541762" /> |

**2. 前作の反省を設計に反映した**
前作で起きたクラスの肥大化とAudio周りの混乱を受け、1クラス1責務を徹底し、音を鳴らすオブジェクト自身がAudioSourceを持つ構成に作り直しました。実装前に仕様書で作る範囲と動きを確定させ、後付けによる複雑化を防いでいます。
→ [仕様書](https://github.com/Shuto0577/Scripts/tree/main/CaringFailures/Docs)

**3. 約2か月半で形にするための効率化**
Audio編集、UI一括設定、アイテムアイコン生成、Lightの影設定などのエディタツールを導入し、繰り返し作業を削減しました。

## スクリプト
こちらに置いてあります。
[Scripts/CaringFailures](https://github.com/Shuto0577/Scripts/tree/main/CaringFailures)

## 生成AIの利用について

設計とレビューは自分が行い、実装はAIの補助を受ける分担で開発しました。AIには厳格なルールを課しています（全文：[CLAUDE.md](./CLAUDE.md)）。生成されたコードは必ず読み、不要なUpdate処理やマジックナンバー、意図とずれた箇所は自分で修正しています。

| ツール | 用途 |
| --- | --- |
| Claude / Gemini | コーディング支援、デバッグ、エディタツールの作成 |
| Claude | 一部アニメーション（喜びの舞など）を生成するBlender用スクリプトの作成。待機モーションとのつなぎは手作業で調整 |
| Meshy.AI | 一部の3Dモデルの生成（メインの化け物は除く） |

## 今後の予定

- マルチプレイ対応
- どれだけ長く生き残れるかに挑戦する「エンドレスお世話モード」（構想段階）
- 実績項目の追加
- 単調にならないための突発イベントの考案と実装
- ゲームクリア後のもう1インパクトの追加（現段階では、殺処分をプレイヤー自身で行う（アクション）、殺処分される様子を見るなど）
- 新たな化け物の考案
- 新たなアイテムの考案
