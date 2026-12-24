# PhaseMorph | 閉じた輪郭の頂点対応をねじらない

[配布ZIPをダウンロード](./PhaseMorph-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 実測カードPDF（配布ZIP内: `examples/harbor/card.pdf`） · 主例レビュー（配布ZIP内: `examples/harbor/review.html`） · 無音プレビューGIF（配布ZIP内: `examples/harbor/native/preview.gif`） · 連続認証例（配布ZIP内: `examples/certified/review.html`） · 全3ポーズ最適化（配布ZIP内: `examples/global/review.html`） · 固定対応の保留（配布ZIP内: `examples/held/review.html`） · 認証保留（配布ZIP内: `examples/cert-hold/review.html`） · 方式（配布ZIP内: `METHODS.md`） · 検証（配布ZIP内: `VERIFICATION.md`） · [MIT](LICENSE)

同数の頂点からなる閉じた2D輪郭をアニメーション補間したい。始点や頂点順が別々だと、両端の輪郭が正しくても中間で辺が交差する場合がある。

PhaseMorphは、各輪郭の頂点を足したり削ったりせず、許可された巡回開始位置・方向・固定目印の対応から、**全指定チェックポイントで単純な輪郭を維持する**頂点対応列を選ぶ。全ポーズ間の二乗移動量合計を最少化し、新しいSVG中間フレームを出す。必要な場合は、区間全体の非交差を証明できる十分条件だけで選ぶcertifiedモードが使える。

## すぐ試す

1. ZIP全体を展開して 実測カード（配布ZIP内: `examples/harbor/card.pdf`）、review.html（配布ZIP内: `examples/harbor/review.html`）、preview.gif（配布ZIP内: `examples/harbor/native/preview.gif`） を開く。
2. 主例では無制約最少705の対応がt=4/8で辺2と4の接触を起こすため拒否。チェックポイントを満たす最少747を採用する。両端の形状を維持。frames内の各SVGは編集可能で、rejected-sample.svgは拒否された中間例（使用案ではない）。
3. certified例は固定目印付き3ポーズ、2区間の連続認証に成功。global例は局所的に最安の開始位置をそのまま選ぶと1994だが、全3ポーズの最少は1524。
4. heldは不適合の始点を固定したため保留。cert-holdは主例を連続認証に切り替えたもの。厳密な十分条件が成立せず保留であり、本当に途中で交差することを意味しない。
5. GIFは計算した離散フレームを白背景で並べた無音の確認用プレビュー。GIFの時間は任意の再生速度であり、連続補間や音声を追加していない。

## 自分の輪郭

Python 3.10以上、標準ライブラリのみ。原稿は同数の頂点を持つ単一閉ポリゴンの座標に整理しJSONを複製する。

    python3 phasemorph.py examples/harbor.json my-preview
    python3 -m unittest discover -s tests -v

Windowsは py -3 可。出力先は新規フォルダ。plan.json・review.html、解決時はframes/NNN.svg。HOLDは終了3、不正入力は2。未認証を自動でsampledに切り替えない。

- mode: sampled（指定チェックポイントのみ）またはcertified（十分条件を満たす区間だけ）。
- steps: 2/4/5/8/10。各区間を等分する分数チェック時点。
- color: 不透明RGB。frames: 2～8ポーズ、各3～12頂点（すべて同数）、各軸-48～48整数。自己交差・面積0・重複頂点の原稿は拒否。
- offsets: 開始位置候補、0始まり。未指定は全頂点。reverse: 順方向に加え逆方向を許可するBoolean（既定false）。pins: {track,vertex} の対応（両方0始まり）を明示。最初の輪郭はoffset0・順方向を固定。全候補は最初の巻き方向と一致する必要がある。
- 目的は各連続ポーズ間の対応頂点二乗距離の総和→各ポーズ元頂点index順（同じ始点であれば順方向優先）。近似ではなく指定有限候補内の最少。

## 重要な制約

sampledはサンプル間を保証しない。certifiedは各隣接3点の向きが区間で厳密に一定非ゼロ、各非隣接辺の組で少なくとも一方の動く辺に対して相手の両端が区間全体で同じ厳密な側にあることを確認した場合だけ許可する。この十分条件で認証できない正常な動きもある。

単純な1閉ポリゴン、直線辺、頂点の線形補間、時間均等の模型のみ。曲線・複合輪郭/穴、動的頂点追加、エンジンの補間曲線、物理やアニメーション制作全般は対象外。認証は数学の整数座標模型の区間に適用し、実レンダラーの浮動小数やstroke境界に対する保証ではない。Inkscape 1.4で27 SVG中間フレームの14,727決定点および端点の可視RGB/alphaを確認。GUI・実制作素材・他レンダラーは未検証。
