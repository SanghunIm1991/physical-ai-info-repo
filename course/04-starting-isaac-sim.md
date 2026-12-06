# 第4章 Isaac Sim を始める — 導入から、目的別の手引きまで

要件を満たす計算機が手に入り、いよいよ Isaac Sim を自分で動かせることになったとします。公式の文書は数百ページあり、導入の形だけでも3通り（ほかにクラウドと、自分でビルドする道）、手引きは目的ごとに何十本も並んでいます。どこから手を付ければよいのか、最初の数時間で何ができれば「動かせた」と言えるのかが見えないと、最初の起動が長く待たされるだけで、手が止まりがちです。

この章では、Isaac Sim を導入してから、最初の2つの手引きで「箱を落とす」「ロボットの腕を動かす」を体験し、同じことを Python で行う方法を知り、付属の例とロボットの素材を見て回り、自分の目的に合った手引きの流れへ進むまでを、順に案内します。第2章で学んだ部品（OpenUSD のステージ・物理・OmniGraph・Python）が、実際の画面と操作のどこに現れるのかも、その場その場で結びつけます。

- 前提: [第2章](02-isaac-sim.md)（Isaac Sim の部品）、[第3章](03-running-isaac-sim.md)（要件と、手元で動かせないときの道筋）
- 確認日: 2026-12-06〜2026-12-07。公式の文書の Isaac Sim 6.2.0 の版（URL に `/6.2.0/` を含む版を固定したページ）を読んで書いています。メニューの名前・コマンド・数値は版によって変わるので、別の版を使うときは、その版の文書で確かめてください。
- 期待する結果の出どころ: この章の「期待する結果」は、公式の文書の記述から想定したもので、実際に動かした表示ではありません。
- 進め方: 手元で動かせる人は、7節と8節の手引きを、公式の手引きのページを横に開きながら手を動かしてください。動かせない人は、各手順の「期待する結果」と解説を読めば、何が起きるのかを理解できるように書いています。

## 0. 学習目標

1. 自分の環境に合った Isaac Sim の導入の形（ワークステーション・pip・コンテナ・クラウド）を選び、導入と最初の起動の流れと、そこで待たされる理由を説明できる。
2. Isaac Sim の画面の主な部分（ビューポート・ステージの木・プロパティ・再生のボタン）の役割を説明できる。
3. 最初の2つの手引き（箱を落とす・ロボットの腕を動かす）の手順と、そこで起きていることを、第2章の部品と結びつけて説明できる。
4. 3つの開発の方法（GUI・拡張・単体の Python）の違いを説明し、目的に合わせて選べる。
5. 付属の例・ロボットの素材・目的別の手引きの流れから、次に何を試すかを選べる。

## 1. 全体像

![Isaac Sim を始める道のりの図。左の列「始め方の段階（上から順に）」に、上から順に5つの段階の箱が下向きの矢印でつながる。「導入（3〜5節）ワークステーション・pip・コンテナ」「初めての起動と画面（6節）シェーダーの準備で数分〜10分」「最初の2つの手引き（7・8節）箱を落とす・ロボットの腕を動かす」「同じことを Python で（9節）拡張・単体の Python」「例と素材を見て回る（10節）Robotics Examples・ロボットの素材」。最後の箱から右へ矢印が伸び、右の枠「目的別の流れ（11節。1つを選ぶ）」につながる。右の枠の中には「移動ロボットを ROS 2 で動かす」「腕で物を拾って置く」「移動ロボットのデータを集める（MobilityGen）」「認識のための合成データ（Replicator・Cosmos）」「学習した方策を動かす（Isaac Lab から）」の5つの箱が並ぶ](../img/course_isaac_sim_start.svg)

<details>
<summary>同じ図（mermaid版）</summary>

```mermaid
flowchart LR
    subgraph PATH["始め方の段階（上から順に）"]
        direction TB
        S1["導入（3〜5節）<br>ワークステーション・pip・コンテナ"]
        S2["初めての起動と画面（6節）<br>シェーダーの準備で数分〜10分"]
        S3["最初の2つの手引き（7・8節）<br>箱を落とす・ロボットの腕を動かす"]
        S4["同じことを Python で（9節）<br>拡張・単体の Python"]
        S5["例と素材を見て回る（10節）<br>Robotics Examples・ロボットの素材"]
        S1 --> S2 --> S3 --> S4 --> S5
    end
    subgraph GOAL["目的別の流れ（11節。1つを選ぶ）"]
        direction TB
        G1["移動ロボットを ROS 2 で動かす"]
        G2["腕で物を拾って置く"]
        G3["移動ロボットのデータを集める<br>MobilityGen"]
        G4["認識のための合成データ<br>Replicator・Cosmos"]
        G5["学習した方策を動かす<br>Isaac Lab から"]
    end
    S5 --> GOAL
```

</details>

図は、左の列を上から順に進み、最後に右の枠から目的に合う流れを1つ選ぶ、と読みます。左の列の5つの箱（3〜10節）は、どの目的の人にも共通の土台です。右の枠の5つは、公式の文書が「Top 5」として最初に挙げている手引きの流れです（並びと分け方は、公式の「Top 5」の並びに従いました）。右の枠に進む前に左の列を終えておくのは、このリポジトリの勧めです。

## 2. 導入の形を選ぶ

Isaac Sim 6.2.0 の公式の文書は、自分の計算機に入れる形として、次の3つを用意しています。手元の計算機が要件（第3章の1節）に届かない場合は、第3章の3節のクラウドや別の計算機の道筋を使います。

| 形 | 何を入れるか | 対応する OS | 向いている人 | デメリット |
|---|---|---|---|---|
| ワークステーション | 公式の配布の zip を展開した一式。GUI のアプリと、Python を実行する仕組み（`python.sh`・`python.bat`）、例（`standalone_examples` のフォルダ）が入る | Linux（x86_64。aarch64 は DGX Spark だけ。Jetson は対象外〈第3章の1節〉）、Windows | まず画面で触ってみたい人。最初の手引き（7節・8節）は、この形の起動のコマンドで書かれている | 展開に大きな空き容量が要る（3節） |
| pip〈Python のパッケージを入れる道具〉 | 自分で作った Python の環境に、`isaacsim` のパッケージを入れる | Linux、Windows（どちらも Python 3.12 が要る） | 自分の Python のプログラムや、ほかの Python のライブラリと組み合わせたい人 | Python の環境づくりの知識が要る。ほかのパッケージの版とぶつかることがある（4節） |
| コンテナ | NVIDIA の配布の場所（NGC）から、Isaac Sim のコンテナのイメージを取得して動かす | Linux だけ | 画面の無いサーバーやクラウドで動かす人（第3章の B・C の道筋） | 画面はストリーミングで手元に送る。Docker の知識が要る（5節） |

どれにするか迷ったら、**手元の PC で動かすならワークステーションの形から始める**のが、公式の手引きをそのまま追える道です（このリポジトリの勧め）。公式の文書は、ワークステーションの形を「GPU のある Windows か Linux で、GUI のアプリとして Isaac Sim を動かしたい場合に勧める」と説明しています。デメリットは、空き容量を大きく使うことと、自分の Python の環境とは別の Python で動くことです。後から pip の形やコンテナの形に移ることもできるので、最初の選択で困ることは少ない、と考えてよいでしょう。なお、GitHub の公式のリポジトリから自分で作る（ビルドする）道もありますが、この章では扱いません。

## 3. ワークステーションの形で導入する

### 3-1. 準備

- **空き容量**: 公式の手引きは、少なくとも 50 GB の空きを残すよう求めています。ダウンロードした zip と展開した一式で、一時的に約 40 GB を使うためです。
- **GPU のドライバ**: 要件のページは、x86_64 の計算機で Isaac Sim を試験したドライバの版として、Linux で 595.58.03、Windows で 595.97 を挙げています（aarch64〈DGX Spark〉は 580.159.03。「この版で試験した」という意味で、推奨の版は別の技術の要件のページに案内されています）。手元のドライバの版は、第3章の2節の `nvidia-smi` の表の上の行で確かめられます。
- **Linux の場合**: 展開に使う `unzip` を入れておきます。
- **ネットへの接続**: ロボットや部屋などの素材（アセット）は、既定では、使うときにインターネットの素材の置き場所から HTTPS で読み込みます。会社などの、外への通信が制限されたネットワークでは、要件のページが示す素材の置き場所への HTTPS の通信を許すか、手元に置く素材の一式（local asset packs）を使います。

### 3-2. ダウンロードと展開

公式の文書の Latest Release の節から、自分の OS 向けの最新の配布の zip（6.2.0 では `isaac-sim-standalone-6.2.0-linux-x86_64.zip` などの名前）をダウンロードフォルダに保存し、`isaacsim` という名前のフォルダに展開します。公式の手引きのコマンドは次のとおりです（Linux の x86_64 の例。aarch64 は zip の名前の `x86_64` が `aarch64` になります）。

```bash
mkdir ~/isaacsim

cd ~/Downloads

unzip "isaac-sim-standalone-6.2.0-linux-x86_64.zip" -d ~/isaacsim

cd ~/isaacsim

./post_install.sh

./isaac-sim.sh
```

Windows では、公式の手引きは、次のコマンド（コマンド プロンプトの書き方）で、Windows に付いている `tar` を使って `C:\isaacsim` に展開しています。展開がうまくいかない場合は、ワークステーションの導入の手引きの手順の文（「`C:\` に `isaacsim` というフォルダを作り、そこに zip を展開する」）のとおり、ほかの方法で展開してもかまいません。

```bat
mkdir C:\isaacsim

cd %USERPROFILE%/Downloads

tar -xvzf "isaac-sim-standalone-6.2.0-windows-x86_64.zip" -C C:\isaacsim

cd C:\isaacsim

post_install.bat

isaac-sim.bat
```

`post_install` は、手引きで使う例（拡張の例）へのリンク（シンボリックリンク）を作るスクリプトで、導入の後に一度だけ実行します。Windows では、`post_install.bat` をダブルクリックしてもかまいません。最後の行の `isaac-sim.sh`・`isaac-sim.bat` が、Isaac Sim のアプリを起動するスクリプトです。2回目からは、`isaacsim` のフォルダでこの行だけを実行します。

**期待する結果**（公式の文書の記述から想定。未検証）: まずコマンドの窓（ターミナル）で、スクリプトが次々に実行されます。途中で Omniverse へのログインを求められることがあります。その後、Isaac Sim の GUI の窓が、何も映っていない状態で開き、使えるようになるまでに、初回は 5〜10 分かかることがあります。ターミナルに、読み込みが終わったことを示す最後のメッセージが出るまで待ちます。

### 3-3. 初回の起動が遅い理由

初回の起動が遅いのは、**シェーダーのキャッシュ**を作っているためです。シェーダーは、GPU の上で描画の計算を行う小さなプログラムで、Isaac Sim の RTX の描画（第2章の4節）は、これを多数使います。初回は、それを手元の GPU 向けに用意して保存（キャッシュ）するので時間がかかり、2回目からは保存したものを使うので速くなります（シェーダーの説明は、このリポジトリの補足です。公式の文書は、初回の起動でシェーダーのキャッシュを用意するので時間がかかる、と書いています）。ワークステーションの形には、起動の前にキャッシュを作っておくスクリプト（Linux は `warmup.sh`、Windows は `warmup.bat`）も付いています。

### 3-4. 互換性の確認のアプリ

導入した一式には、手元の計算機が要件を満たすかを調べる小さなアプリ（Isaac Sim Compatibility Checker）が付いています。Linux では `isaac-sim.compatibility_check.sh`、Windows では `isaac-sim.compatibility_check.bat` を、`isaacsim` のフォルダで実行します。

```bash
./isaac-sim.compatibility_check.sh
```

**期待する結果**（公式の文書の記述から想定。未検証）: 窓が開き、次の項目の判定が色で示されます。緑は「とても良い」、薄い緑は「良い」、橙は「足りるが、より多くを勧める」、赤は「足りない・対応しない」です。

| まとまり | 調べる項目 |
|---|---|
| NVIDIA の GPU | ドライバの版、RTX の GPU か、GPU のメモリ |
| CPU・主記憶・保存の領域 | CPU、CPU のコア数、主記憶、空き容量 |
| その他 | OS、画面（ディスプレイ） |

窓には「Test Kit」のボタンもあり、押すと、画面の無い最小の Kit のアプリ（第2章の5節の Omniverse Kit）を起動して、動いたかどうかを表示します。

### 3-5. 調子がおかしいときの2つの手

公式の文書は、キャッシュや設定の食い違い（例えば、別の形で入れた Isaac Sim との版の違い）で動きがおかしくなった場合に、次の2つを挙げています。

- 起動のコマンドに `--reset-user` を付けて、利用者の設定を既定の状態に戻す（`./isaac-sim.sh --reset-user`）。
- `clear_caches.sh`（Windows では `clear_caches.bat`）で、手元のキャッシュを消す。消した後の起動は、3-3節のキャッシュを作り直すので、また時間がかかります。

## 4. pip の形で導入する

pip の形では、Isaac Sim を Python のパッケージとして、自分の Python の環境に入れます。公式の手引きの要点は次のとおりです。

- **Python 3.12 が要る**。Linux では、さらに GLIBC（Linux の基本のライブラリ）の 2.35 以上が要る（`ldd --version` で確かめる）。Windows では、長いパスを扱えるようにする設定（long path support）が要ることがある。
- **専用の Python の環境に入れる**。公式の手引きは、仮想環境（venv や conda）を作ることを強く勧め、既にある環境に入れると、Isaac Sim が版を固定しているパッケージ（Newton・Warp・MuJoCo など）に合わせて、その環境に入っていたパッケージの版が上げ下げされたり置き換わったりしうる、と警告しています。
- **先に PyTorch を入れる**。手引きは、CUDA に対応した PyTorch（例: CUDA 12 向けの 2.11.0）を先に入れる手順を示しています。
- 本体は、NVIDIA のパッケージの置き場所を加えて入れる。

```bash
pip install isaacsim[all,extscache]==6.2.0.0 --extra-index-url https://pypi.nvidia.com
```

`all` は主なパッケージをすべて、`extscache` は Isaac Sim が使う拡張（第2章の5節）を前もって入れておく指定です。ほかに、互換性の確認のアプリだけを入れる `compatibility-check`、ROS 2 とつなぐ部品を入れる `ros2` の指定もあります。

- **使用許諾（EULA）に同意する**。Isaac Sim を使うには、Omniverse の使用許諾に同意する必要があります。初めて `isaacsim` を読み込んだときに、同意するかを尋ねられ、同意しないと実行が止まります。尋ねられないようにするには、環境変数 `OMNI_KIT_ACCEPT_EULA` を `YES` にします。同意する前に、表示される使用許諾の文書を読んでください。
- **起動する**。仮想環境の中で、次のコマンドで標準の Isaac Sim のアプリが起動します。

```bash
isaacsim
```

**期待する結果**（公式の文書の記述から想定。未検証）: 初回は使用許諾への同意を尋ねられ、同意すると、標準の Isaac Sim のアプリの窓が開きます。初回の起動が遅いのは、3-3節と同じ理由です。

pip の形では、ワークステーションの形の `isaac-sim.sh`・`python.sh` を使いません。自分の Python のプログラムは、仮想環境の `python` でそのまま実行します（9節の単体の Python）。

## 5. コンテナの形で導入する

コンテナの形（第3章の4節）では、Linux の計算機で Isaac Sim のコンテナを動かし、画面はストリーミング（第3章の5節）で手元に送ります。第3章で扱わなかった、最初の起動に関わる点を補います。

- **2つの同意の指定**: 公式の手引きの `docker run` のコマンドには、`-e "ACCEPT_EULA=Y"`（使用許諾への同意）と `-e "PRIVACY_CONSENT=Y"`（利用の情報の収集への同意）が入っています。公式の文書によれば、後者は、付けなければ情報の収集に参加しない（オプトアウトする）ことができます。手引きのコマンドを写すときは、この指定の意味を確かめてから付けるかどうかを決めてください。
- **キャッシュの保存の場所**: 手引きのコマンドは、`~/docker/isaac-sim/` の下のいくつかのフォルダを、コンテナの中のキャッシュ・設定・ログの場所に結びつけて（`-v` の指定）います。これにより、3-3節のシェーダーのキャッシュがコンテナを消しても残り、2回目からの起動が速くなります。
- **起動の完了の合図**: コンテナの中で、画面の無い形で起動するスクリプト（`./runheadless.sh -v`）を実行し、ターミナルかログに `Isaac Sim Full Streaming App is loaded.` という行が出るまで待ってから、ストリーミングのアプリでつなぎます。

## 6. 画面の見方

起動したら、まず画面の主な部分の名前と役割を押さえます。公式の手引きで指示に出てくる名前を、第2章の部品と対応づけると、次のようになります。

| 画面の部分 | 場所（既定の配置） | 役割 | 第2章との対応 |
|---|---|---|---|
| メニューバー | いちばん上 | `File`・`Create`・`Window`・`Tools` などのメニュー。物や光やロボットを足すのは `Create` | — |
| ビューポート（Viewport） | 中央 | 場面の 3D の映像。物を選び、動かす | 描画（4節） |
| ステージの木（Stage） | 右上 | 場面の中の要素の一覧。`/World/Cube` のような道筋で木の形に並ぶ | OpenUSD のステージとプリム（2節） |
| プロパティ（Property） | 右下 | 選んだ要素の値の一覧。位置・大きさ・物理の設定などを見る・変える | プリムの属性（2節） |
| 再生のボタン（Play） | 左端の道具の列 | 押すと物理の計算が始まり、時間が進む | 物理（3節） |
| コンテンツの閲覧（Content Browser） | 左下 | 素材（ロボット・場面）を探して読み込む | — |

ビューポートで物を選んだら、キーボードの `W`（移動）・`E`（回転）・`R`（大きさ）で、操作の取っ手（ギズモ）を切り替えられます。`Esc` で選択を外します。

## 7. 最初の手引き 1 — 箱を落とす

公式の最初の手引き（Isaac Sim Basic Usage Tutorial）は、何も無い場面から、床・光・箱を置き、物理の性質を足して、箱を床に落とすまでを行います。手引きには GUI・拡張・単体の Python の3つのタブがあり、どれも同じ結果になります。ここでは GUI のタブの流れを説明し、9節で Python の2つを扱います。

| 手順 | 操作 | 何が起きるか |
|---|---|---|
| 1 | `File > New` | 新しい空の場面（ステージ）を作る |
| 2 | `Create > Physics > Ground Plane` | 床（地面の平面）を置く |
| 3 | `Create > Lights > Distant Light` | 遠くからの光（太陽のような平行な光）を置く |
| 4 | `Create > Shape > Cube` | 箱を置く |
| 5 | 左端の矢印のボタン（Play）を押す | 時間が進むが、箱は動かない |
| 6 | ステージの木で `/World/Cube` を選び、プロパティの `Add` から `Physics` → `Rigid Body with Colliders Preset` を選ぶ | 箱に、物理の性質（質量など）と衝突の形を足す |
| 7 | もう一度 Play を押す | 箱が重力で落ち、床にぶつかって止まる |

**期待する結果**（公式の手引きの記述から想定。未検証）: 手順5では、時間が進んでも箱は宙に浮いたままです。手順7で、箱が落ちて床にぶつかります。なお、公式の手引きは、光を置いても、光を返す物が場面に無ければ暗いままだ、と注意しています。

この手引きの要点は、**見た目の箱と、物理の箱は別のもの**だということです。手順4で置いた箱は、公式の手引きの言葉で「見た目だけの（visual）箱」で、質量も衝突の形も持たないので、重力で落ちず、ほかの物ともぶつかりません。手順6で、第2章の3節の**剛体**（形の変わらない物体）としての性質と、ぶつかるための**衝突の形**を、プリムの属性として足して初めて、物理の計算の対象になります。公式の手引きによれば、この2つは別々に足すこともでき、「ぶつかるが落ちない物」や「落ちるがぶつからない物」も作れます。

## 8. 最初の手引き 2 — ロボットの腕を動かす

2つめの手引き（Basic Robot Tutorial）は、1つめを終えた前提で、ロボットの腕（Franka Emika Panda。腕と、2本の指のグリッパーを持つ）を置き、関節の性質を調べ、画面の操作で関節を動かします。

| 手順 | 操作 | 何が起きるか |
|---|---|---|
| 1 | `File > New Stage` | 新しい場面を作る |
| 2 | `Create > Robots > Franka Emika Panda Arm` | 腕のロボットが場面に現れる |
| 3 | `Tools > Physics > Physics Inspector` を開き、Franka を選ぶ | 右に窓が開き、各関節の動ける範囲（上限と下限）と既定の位置が並ぶ。右上のメニューから、関節の硬さ（stiffness）と減衰（damping）も見られる |
| 4 | `Tools > Robotics > OmniGraph Controllers > Joint Position` を開き、`Robot Prim` に Franka を加えて `OK` | 関節の位置を指令するための OmniGraph のグラフが自動で作られる |
| 5 | ステージの木で `Graph > Position_Controller` の中の `JointCommandArray` を選ぶ | プロパティに、関節ごとの目標の値（根元の関節から順）が並ぶ |
| 6 | Play を押し、プロパティの値をドラッグするか入力する | 値に合わせて腕が動く |

**期待する結果**（公式の手引きの記述から想定。未検証）: 手順2で腕が現れ、手順6で値を変えると、腕の姿勢が変わります。手順3の窓で値を変えると、その場で腕が動き、緑のチェックの印を押すと、その値が新しい既定の値になります。

この手引きでは、第2章の部品が2つ現れます。1つは**関節機構**（第2章の3節）で、Physics Inspector に並ぶ関節の範囲・硬さ・減衰は、関節機構の属性です。第2章の2節で「シミュレーションと実機の差の多くは、この調整の段階で生まれる」と書いた、関節の駆動の強さ（ゲイン）は、ここの硬さと減衰に当たります。もう1つは **OmniGraph**（第2章の5節）で、手順4は、「目標の値を集める箱 → ロボットの関節に指令する箱」をつないだグラフを、近道の道具で自動で作っています。`Window > Graph Editors > Action Graph` で、作られたグラフを箱と線の形で見られます。

公式の手引きは、この2つの次に、画面での組み立てを扱う「Robot Setup Tutorials」（車輪のロボットを題材にした初心者向けの手引きを含む）を勧めています。

## 9. 同じことを Python で — 3つの開発の方法

7節と8節は画面の操作で行いましたが、Isaac Sim では、画面でできることのほとんどを Python でも行えます。公式の文書は、開発の方法を次の3つに分けています。

| 方法 | 特徴（公式の文書による） | 公式の文書が勧める使い道 |
|---|---|---|
| GUI | 仮想の世界を作り、シミュレーションするための、目で見て分かる専用の道具 | 場面づくり、ロボットの組み立て、センサーの取り付け、OmniGraph での処理の組み立て、ROS とのつなぎの準備 |
| 拡張（Extension） | 画面と並行して動き、ステージを操作できる。ファイルを保存するとその場で変更が反映される（ホットリロード） | Python の短いコードの試し、操作の画面づくり、自分用の機能の部品、実時間で動かす用途 |
| 単体の Python（Standalone Python） | 物理と描画の時間の進め方を、プログラムで決められる。画面を出さずに（ヘッドレスで）動かせる | 強化学習の大規模な学習、場面の作成と変更を系統立てて大量に行う |

拡張と単体の Python は、同じ Python の API（プログラムから呼ぶ機能の窓口）を使います。違いは**時間の進め方**です。

- **拡張**では、Isaac Sim の画面が動いている中でコードを実行します。描画はビューポートが開いた時点から、物理は Play を押した時点から、コードとは関係なく進みます。コードは1回実行するとそれで終わるので、物理の1刻みごとに何かをしたい場合は、「物理を1刻み進めるたびに呼ばれる関数（コールバック）」を登録します。
- **単体の Python**では、プログラムの最初で Isaac Sim のアプリを起動し、プログラムの中のループで「物理を1刻み進める → 描画する」を自分で呼びます。そのため、例えば「場面の条件を無作為に変える処理が終わってから、次の1刻みに進む」ことを確実にできます。公式の文書は、これを、学習・ROS へのメッセージの送る速さの調整・画面を出さずに速く動かす用途に向く理由として挙げています。

### 9-1. 拡張の形 — Script Editor

拡張の形を手軽に試すには、`Window > Script Editor` を開き、Python のコードを貼って `Run` を押します。7節と8節の手引きの「Extension」のタブには、床・光・箱を置き、物理の性質を足し、ロボットを読み込んで関節の位置を読む・指令するまでの、短いコードが順に載っています。確認日の時点の 6.2.0 の手引きのコードは、`isaacsim.core.experimental` という名前の部品（`GroundPlane`・`Cube`・`RigidPrim`・`Articulation` など）を使っています。手引きは、これらの部品が、OpenUSD と物理エンジンの元の API を包んだものだと説明し、同じことを OpenUSD の元の API で書く例も並べています（元の API は長くなるが、属性を1つずつ細かく扱える）。

### 9-2. 単体の Python の形 — `python.sh`

ワークステーションの形では、単体の Python のプログラムを、`isaacsim` のフォルダの `python.sh`（Windows では `python.bat`）で実行します。これは、Isaac Sim に付いている Python を、必要な設定を済ませた状態で起動するスクリプトです。7節と8節の手引きと同じことを行うプログラムが、`standalone_examples/tutorials/getting_started/` に入っています。

```bash
./python.sh standalone_examples/tutorials/getting_started/getting_started.py

./python.sh standalone_examples/tutorials/getting_started/getting_started_robot.py
```

Windows では、`python.bat standalone_examples\tutorials\getting_started\getting_started_robot.py` のように、`python.bat` と `\` の区切りで実行します。

**期待する結果**（公式の手引きの記述から想定。未検証）: 1つめのプログラムは、7節と同じ床・光・箱の場面を作ります。2つめのプログラムは、床と光の場面に、Franka の腕と、車輪の移動ロボット（Nova Carter）の2台を置き、腕と車が動いたり止まったりする4回の区切りを実行し、最後の区切りでは、物理の1刻みごとに車（Nova Carter）の関節の位置をターミナルに表示します。2つめのプログラムは、画面を出す設定（`"headless": False`）で Isaac Sim を起動するので、Isaac Sim の窓が開きます。

画面を出さずに動かすには、プログラムの最初で Isaac Sim のアプリを起動するときの設定で、ヘッドレス（`"headless": True`）を指定します。pip の形（4節）では、同じプログラムを、仮想環境の `python` で実行します。

### 9-3. 3つの方法を組み合わせる

公式の文書は、3つの方法を組み合わせる使い方を勧めています。例えば、場面とロボットの動きの仕組みを GUI で作って USD のファイルに保存し、そのファイルを単体の Python のプログラムで読み込んで、性質を系統立てて変えながら大量に試す、という流れです。GUI で作ったものは、すべて USD のファイルに保存できます（第2章の2節）。

## 10. 例と素材を見て回る — 何ができるのか

最初の2つの手引きを終えたら、付属の例を動かして、Isaac Sim で何ができるのかを一通り見ておくと、次に進む手引きを選びやすくなります。

### 10-1. 画面から開く例（Robotics Examples）

`Window > Examples > Robotics Examples` を選ぶと、画面の左下（コンテンツの閲覧と同じ場所）に例の一覧が開きます。左の分類から例を選び、例の絵を押すと、右側にその例を動かす画面が開きます。`Information` を開くと説明と手順が、`Controls` を開くと例を動かすボタンが、リンクからは例のソースコードと文書が見られます。これらの例は、どれも拡張として作られているので、ソースコードを書き換えて保存すると、その場で反映されます（9節のホットリロード）。

確認日の時点の 6.2.0 の文書に載っている分類と例は、次のとおりです。

| 分類 | 例 | 何が見られるか |
|---|---|---|
| Sensors | LIDAR、Custom Pattern Range Sensor、IMU、Contact | 距離（PhysX の LiDAR と、走査の形を自分で決める距離のセンサー）・加速度と角速度（IMU）・接触を測るセンサー。第2章の4節の RTX の LiDAR とは別の、物理の側で作る方式の例 |
| Input Devices | Kaya Gamepad、OmniGraph Keyboard | ゲームパッドやキーボードを OmniGraph でつなぎ、ロボットを操作する |
| Manipulation | Follow Target（cuMotion）、Graph Planner、Bin Filling、Replay Follow Target、Surface Gripper、Franka Pick Place、Follow Target（UR10）、UR10 Palletizing | 腕のロボットが目標を追う・障害物をよける経路を計画する・吸着のグリッパーで容器に物を詰める・物を拾って置く・コンベヤーの箱をパレットに積む |
| Multi-Robot | RoboParty、RoboFactory | 種類の違う複数のロボット、または複数の腕が同時に作業する |
| General | Hello World | 自分の拡張を作るときのひな形 |
| Policy | Quadruped、Humanoid、Franka | Isaac Lab で学習した方策（第2章の7節）で、四脚（Boston Dynamics の Spot）・人型（Unitree の H1）・腕（Franka）を動かす |
| Import Robots | Carter URDF、Franka URDF、Kaya URDF、UR10 URDF | URDF（第2章の2節）からロボットを読み込む |
| Tutorials | Part I: Basics、Part II: Robot | 7節・8節の手引きと同じ内容 |

例えば Policy の Humanoid は、空の場面を作り、`Robotics Examples > POLICY > Humanoid` を選んで `LOAD` を押すと、平らな地面を歩くように学習した方策で H1 が動き、矢印のキーで前進・左右の旋回を指示できます（公式の手引きの記述による）。学習した方策が、シミュレーションの中のロボットを実際に動かす様子を、最も手軽に見られる例です。

### 10-2. 単体の Python の例

`standalone_examples` のフォルダには、単体の Python の例が多数入っています。いちばん小さな例は、Isaac Sim のアプリを起動して終えるだけのものです。

```bash
./python.sh standalone_examples/api/isaacsim.simulation_app/hello_world.py
```

**期待する結果**: 公式の文書は、この例を単体の例の実行の仕方の見本として挙げているだけで、表示の内容を書いていないため、この教材でも想定を示しません。どの例も、何をするかはプログラムの冒頭の説明とソースコードで確かめられます。

公式の文書は、例は**同じ Isaac Sim の一式（同じ版）に付いているものを使う**よう注意しています。インターネットで見つけた古い版の例は、6.x で名前が変わった API や素材の置き場所（公式の文書に、6.0・6.1 への移行の手引きがある）のために、そのままでは動かないことがあります（理由の説明は、このリポジトリの補足です）。

### 10-3. ロボットの素材

Isaac Sim には、シミュレーションにすぐ使えるロボットの素材が付いており、コンテンツの閲覧の `Isaac Sim/Robots` の下で探せます。確認日の時点の 6.2.0 の文書の一覧は、次の8つの種類に分かれています。

| 種類 | 数 | 内容 |
|---|---|---|
| 車輪（Wheeled） | 14 | 左右の車輪の速さの差で曲がる移動ロボットなど |
| 腕（Manipulator） | 70 | ロボットの腕・手・グリッパー（つかむ部品） |
| 人型（Humanoid） | 14 | 人型のロボット |
| 四脚（Quadruped） | 15 | 4本の脚のロボット |
| 全方向（Holonomic） | 2 | どの向きにもそのまま動ける移動ロボット |
| 空中（Aerial） | 4 | ドローンなど |
| 単純な見本（Simple） | 8 | Isaac Sim に付いている、単純にした参照用のロボット |
| 移動する腕（Mobile Manipulator） | 4 | 移動ロボットに腕を載せたもの |

このほか、一部のロボットには、Newton（第2章の3節）でも読み込めるように作り直した版が `Isaac Sim/Robots_Multiphysics` の下にあります。公式の文書によれば、これらは確かめの途中のものを含み、すべての素材の変換と確かめが済んだら、将来の版で元の素材を置き換える予定です。

素材は 3-1節のとおりインターネットから読み込むので、大きなロボットや場面は、読み込みに時間がかかることがあります。公式の文書は、`Window > Utilities > Activity Progress`（拡張 `omni.activity.ui` を有効にして使う）で、読み込みの進み具合を見る方法を示しています。

## 11. 目的別の流れ — 次に何をするか

ここまでで、Isaac Sim の基本の操作と、何ができるかの全体を見ました。この先は、自分の目的に合わせて、公式の文書の手引きの流れを1つ選んで進みます。公式の文書が「Top 5」として最初に挙げている流れは、次の5つです。

| 目的 | 公式の手引きの流れ | 何をするか（公式の文書による） | 前提・注意 |
|---|---|---|---|
| 移動ロボットを ROS 2 で動かす | Bring a new mobile base and navigate with ROS2 | Clearpath の屋内向けの車輪のロボット（Dingo-D）を URDF から読み込み、物理と衝突の性質を整え、センサーを付け、ROS 2 のトピックの送受信をつなぎ、移動の仕組み（ナビゲーションのソフトウェア）で場面の中を動かす | ROS 2 を入れ、ROS 2 とつなぐ拡張（`isaacsim.ros2.bridge`）を有効にし、公式の ROS 2 のワークスペース（IsaacSim-ros_workspaces）を取得して読み込んでおく。公式は ROS 2 の Humble と Jazzy を勧めている。この手引きは物理が PhysX のときだけに対応 |
| 腕で物を拾って置く | Manipulator workflow: URDF to pick and place | 腕とグリッパーを URDF から読み込んで組み立て、関節の駆動・範囲・ゲインを確かめ、動きの計画と実行の仕組みを選び、拾って置く作業を、決めた合格の基準で確かめる（7つの段階と、任意の ROS 2 の段階） | 先に Robot Setup Tutorials の車輪のロボットの初心者向けの手引きを終える。各段階の終わりに確かめる点があり、失敗したら、どの層（素材・駆動・計画・つかみ方など）の問題かを表で切り分ける |
| 移動ロボットのデータを集める | Data Generation with MobilityGen | 移動ロボット（Jetbot・Carter の車輪、Spot の四脚、H1 の人型）を、キーボードやゲームパッドでの操作、または無作為な動きで走らせ、軌跡（ロボットの位置と関節の状態）を記録する。記録を画面無しで再生して、カメラの画像（色・深度・領域分けなど）を描き出す。走れる場所を示す地図（占有の格子の地図）を先に作る | MobilityGen を使うときは、常に複数の GPU での描画を切る起動の指定（`--/renderer/multiGpu/enabled=false`）を付ける（複数の GPU の計算機で付けないと、CUDA のエラーや異常終了が起きうる） |
| 認識のための合成データを作る | Cosmos Synthetic Data Generation（と Replicator の手引き） | 倉庫の中を自動で走る移動ロボット（Nova Carter）の前のカメラから、色の画像・深度・物ごとの領域分け・輪郭などを同時に書き出し、Cosmos Transfer（シミュレーションの映像を、材質や照明の違う写実的な映像に変える NVIDIA のモデル。[`topics/cosmos.md`](../topics/cosmos.md)）の入力にする | Replicator（第2章の7節）の書き出しの仕組みと、単体の Python か Script Editor での実行に慣れていることが前提。Replicator の手引きは、場面を基にする・物を基にするなど、作り方ごとに分かれている |
| 学習した方策を動かす | Humanoid workflow: Train locomotion in AGILE and deploy in Isaac Sim | 人型のロボット（Unitree H2）の歩き方を、Isaac Lab の環境の考え方を土台にした学習の枠組み（AGILE）で強化学習させ、学習した方策を Isaac Sim の単体の Python（または Isaac ROS）で動かす（5つの段階） | Linux の計算機が要る。手前の一歩として、10-1節の Policy の例と、Isaac Lab で学習した方策を Isaac Sim で動かす手引き（Deploying policies in Isaac Sim）がある |

どの流れも、1つの手引きで終わらず、いくつもの段階に分かれています。腕と人型の流れの手引きは、段階ごとに「次へ進む前に確かめる点」を置き、失敗したときに、どの層に戻るかを表で示しています。第7章の7つの段階のうち、④シミュレーションでの評価（SIL）には主にこの表の上の2つ（ROS 2 で動かす・腕で拾って置く）と最後の1つ（学習した方策を動かす）が、②データには MobilityGen と合成データの2つがつながります（この対応は、このリポジトリの整理です）。

Top 5 のほかにも、公式の文書には、手引きのまとまりとして次の9つがあります。

| まとまり | 内容 |
|---|---|
| Core API Tutorial Series | Python の API で場面を操作し、ロボットを制御する入門 |
| Robot Setup Tutorials | 画面でのロボットの組み立てと、素材の整え方 |
| Importer and Exporter Tutorials | URDF・MJCF などの読み込みと、URDF の書き出し |
| Isaac Lab Tutorials | Isaac Sim での強化学習 |
| ROS Tutorial Series | ROS 2 とのつなぎ方 |
| Synthetic Data Generation Tutorials | 学習用のデータの合成 |
| Sensor Tutorials | RTX の描画で作るセンサーと、物理で作るセンサー |
| Robot Motion Tutorial Series | 動きの生成と、ロボットの振る舞いのプログラム |
| OmniGraph Tutorials | OmniGraph のグラフの作り方 |

## 12. つまずきやすい点

公式の文書の注意から、始めたばかりの時期につまずきやすい点をまとめます。

| 起きること | 原因・対処（公式の文書による） |
|---|---|
| 初回の起動で、窓が何も映らないまま長く待たされる | シェーダーのキャッシュを作っている（3-3節）。初回は 5〜10 分かかることがある。ターミナルの最後のメッセージが出るまで待つ |
| ロボットや場面が読み込めない・遅い | 素材をインターネットから読み込んでいる（3-1節）。外への通信の制限を確かめるか、手元に置く素材の一式を使う |
| 展開や導入の途中で失敗する | 空き容量の不足（3-1節。50 GB 以上の空き）、Windows の長いパスの制限（4節） |
| 動きがおかしい、前に入れた別の版の影響が疑われる | `--reset-user` で設定を戻す、`clear_caches` でキャッシュを消す（3-5節） |
| インターネットで見つけた例が動かない | 版の違い。同じ一式に付いている例を使い、6.x への移行の手引きを確かめる（10-2節） |
| Isaac Lab の方策・ROS のワークスペースと組み合わせると動かない | 版の組み合わせ。公式の文書の「Cross-product compatibility」のページで、Isaac Lab・ROS のワークスペース・Newton などとの組み合わせを確かめる |
| pip で入れた後、ほかの Python のプログラムが動かなくなった | 既にある環境に入れたため、版を固定したパッケージが置き換わった。専用の仮想環境に入れ直す（4節） |

## 13. まとめ

- 導入の形は、ワークステーション（zip を展開。Linux・Windows）、pip（Python 3.12 の専用の環境）、コンテナ（Linux だけ）の3つ。手元の PC で始めるなら、公式の手引きをそのまま追えるワークステーションの形が勧めやすい。
- 初回の起動は、シェーダーのキャッシュを作るため 5〜10 分かかることがある。要件は、付属の互換性の確認のアプリで確かめられる。
- 画面は、ビューポート（描画）・ステージの木（OpenUSD のプリム）・プロパティ（属性）・Play（物理を進める）を押さえる。
- 最初の手引きで、見た目の箱に剛体と衝突の形を足すと物理の対象になること、ロボットの関節を Physics Inspector で調べ OmniGraph で動かすことを体験する。
- 開発の方法は GUI・拡張・単体の Python の3つ。拡張と単体の Python は同じ API を使い、違いは時間の進め方（単体の Python は物理と描画の1刻みを自分で進め、画面無しでも動かせる）。
- 付属の例（Robotics Examples、`standalone_examples`）とロボットの素材（8種類）で全体を見てから、公式の Top 5 の流れ（ROS 2 の移動ロボット・腕の拾って置く・MobilityGen・合成データ・方策の展開）から目的に合うものを選ぶ。

次は [第5章 Jetson Thor の基礎](05-jetson-thor.md) です。

## 出典

この章の説明は、次の資料を読んで、このリポジトリの言葉で書いたものです（文章・図・コードの転載はしていません。コマンドは、公式の手引きが示す実行の形を示すために、その行だけを載せています）。確認日はすべて 2026-12-06〜2026-12-07 で、どれも Isaac Sim 6.2.0 の版の文書です。

- 導入の流れ・空き容量・初回の起動・素材の読み込み: [Quick Install](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/installation/quick-install.html)
- ワークステーションの形・互換性の確認のアプリ・`--reset-user`・`clear_caches`・初回の起動の時間: [Workstation Installation](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/installation/install_workstation.html)
- 試験したドライバの版・素材の置き場所への通信: [Isaac Sim Requirements](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/installation/requirements.html)
- pip の形・使用許諾: [Python Environment Installation](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/installation/install_python.html)
- コンテナの形・同意の指定・起動の完了の合図: [Container Installation](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/installation/install_container.html)
- シェーダーのキャッシュを作るスクリプト: [Setup Tips](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/installation/install_faq.html)
- 最初の手引き: [Isaac Sim Basic Usage Tutorial](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/introduction/quickstart_isaacsim.html)・[Basic Robot Tutorial](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/introduction/quickstart_isaacsim_robot.html)
- 3つの開発の方法: [Development Methods](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/introduction/workflows.html)
- `python.sh` とヘッドレス: [Python Environment](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/python_scripting/manual_standalone_python.html)
- 例の開き方と単体の Python の例: [Examples](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/introduction/examples.html)・[Interactive Examples Reference Table](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/introduction/menu_examples.html)
- ロボットの素材: [Robot Assets](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/assets/usd_assets_robots.html)
- 手引きのまとまり: [Tutorial Table](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/introduction/tutorial_list.html)
- Cosmos の合成データ: [Cosmos Synthetic Data Generation](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/replicator_tutorials/tutorial_replicator_cosmos.html)
- 目的別の流れ: [Top 5](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/workflows/top_5/index.html)・[ROS 2 Putting It All Together](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/ros2_tutorials/tutorial_series/tutorial_ros2_putting_it_all_together.html)・[ROS 2](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/ros2_tutorials/index.html)・[Manipulator workflow](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/robot_setup_tutorials/tutorial_manipulator_workflow.html)・[Data Generation with MobilityGen](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/synthetic_data_generation/tutorial_replicator_mobility_gen.html)・[Perception Data Generation (Replicator)](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/replicator_tutorials/index.html)・[Humanoid workflow](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/robot_setup_tutorials/tutorial_humanoid_workflow.html)・[Deploying policies in Isaac Sim](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/isaac_lab_tutorials/tutorial_policy_deployment.html)
