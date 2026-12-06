# 第3章 Isaac Sim を動かす道筋

Isaac Sim は、どの PC でも動くわけではありません。この章では、公式の要件の読み方を学び、手元の PC が要件に届かないときに、どんな道筋で Isaac Sim に触れられるかを、良い点とデメリットを並べて比べます。

- 前提: [第2章](02-isaac-sim.md)（RT コアが要る理由、Isaac Sim と Isaac Lab の関係）
- 確認日: 2026-12-04。要件のページは、DGX Spark での制約を Isaac Sim 6.0 のものとして書いています。コンテナと NVIDIA Brev の手引きは 6.2.0 を例に使っています（確認日の時点の最新の正式な版は 6.2.0）。
- 期待する結果の出どころ: この章のコマンドの「期待する結果」は、公式の文書の記述から想定したもので、実際に動かした表示ではありません。

## 0. 学習目標

1. Isaac Sim の公式の要件の表を読み、手元の PC が届くかを判断できる。
2. 手元で動かせないときの4つの道筋（クラウドの用意された環境・クラウドの計算機・別の計算機・Isaac Sim を使わない学習）を比べ、自分の目的に合うものを選べる。
3. Isaac Sim の画面を遠くの計算機から送る仕組み（ストリーミング）の安全上の注意を説明できる。

## 1. 公式の要件

Isaac Sim の要件のページは、x86_64（ふつうの PC の CPU）の計算機の要件を、3段階で示しています。

| 要素 | 最小 | 良い | 理想 |
|---|---|---|---|
| OS | Ubuntu 22.04・24.04、Windows 11 | 同左 | 同左 |
| CPU | Intel Core i7（第7世代）、AMD Ryzen 5 | Intel Core i7（第9世代）、AMD Ryzen 7 | Intel Core i9（X シリーズ以上）、AMD Ryzen 9・Threadripper 以上 |
| CPU のコア数 | 4 | 8 | 16 |
| 主記憶（RAM） | 32 GB | 64 GB | 64 GB |
| 保存の領域 | SSD 50 GB | SSD 500 GB | NVMe の SSD 1 TB |
| GPU | GeForce RTX 4080 | GeForce RTX 5080 | RTX PRO 6000 Blackwell |
| GPU のメモリ（VRAM） | 16 GB | 16 GB | 48 GB |

表のほかに、要件のページには次の注意があります。

- **RT コアの無い GPU（A100・H100）は対応しない。**（理由は第2章の4節）
- 高度な使い方には、表より多くの主記憶と GPU のメモリを勧める。**Isaac Lab で学習させるには、さらに主記憶と GPU のメモリが要る。**（Isaac Sim の要件のページの注記なので、Isaac Sim の上で Isaac Lab を使う場合の話です。Isaac Sim なしで Isaac Lab を使う道は3節の D）
- GPU のメモリが 16 GB 未満だと、複雑な場面の描画に足りないことがある。最小の要件に届かない GPU では、一部の手引きやベンチマークが動かないことがある。
- Ubuntu 22.04 への対応は非推奨で、将来の版で外される。Windows 10 には対応しない。
- Arm の計算機（aarch64）で対応しているのは DGX Spark（OS は DGX OS 7）だけ。その場合、腕の動きの計画の道具（cuRobo・cuMotion）は使えない。
- コンテナ（4節）で動かす形は、Linux だけに対応する。
- アセット（ロボット・場面の素材）をインターネットから読み込むので、ネットへの接続が要る。

### 要件の読み方

この表で、最初に見るべき行は **GPU** と **GPU のメモリ** です。「GPU」の行の製品名は、その段階の性能の目安として読むのがよく、その製品でなければ動かないという意味ではない、と考えられます（このリポジトリの読み方。要件のページは、各段階の仕様として製品名を挙げているだけです）。ただし、次の2つは特に重く見てください。

1. **RT コアのある GPU であること**（条件）。RT コアの無い GPU は「対応しない」と明記されています。要件に挙がっているのは NVIDIA の RTX の GPU だけです。
2. **GPU のメモリが 16 GB 以上あること**（最小の要件）。下回ると、複雑な場面の描画や、一部の手引き・ベンチマークが動かないことがあります。GPU のメモリは、後から足すことができません。

もう1つ、**Jetson は要件に挙がっていません**。Arm の計算機で挙がっているのは DGX Spark だけです。Jetson Thor を持っていても、Isaac Sim はほかの計算機で動かすことになります（第1章の4節）。

## 2. 手元の PC の確かめ方

Windows か Linux の PC に NVIDIA の GPU が載っていれば、ドライバに付いてくる `nvidia-smi` というコマンドで、GPU の名前と GPU のメモリの大きさを確かめられます。

```bash
nvidia-smi
```

**期待する結果**（実行した表示ではなく、表示の構成を言葉で説明したもの。GPU の名前と数値は PC によって変わる）: 表の上の行に、ドライバと CUDA の版が出ます。GPU の行に、GPU の名前と、GPU のメモリの「使っている量 / 全体の量」（単位は MiB）が出ます。

見る場所は2つです。GPU の名前に **RTX** が入っているか、そしてメモリの欄の右の数（全体の量）が **16 GB（およそ 16,000 MiB）以上**か。`nvidia-smi` が見つからない場合は、NVIDIA の GPU が載っていないか、ドライバが入っていません。

要件に届いていそうなら、Isaac Sim に同梱されている、互換性を確かめる小さなアプリ（Isaac Sim Compatibility Checker）で、より詳しく確かめられます（動かし方と、調べる項目は第4章の3-4節）。

## 3. 手元で動かせないときの4つの道筋

手元の PC が要件に届かない場合の道筋を、4つに分けて比べます。料金はどの公式の手引きにも書かれておらず、提供する会社ごとに違い、変わりやすいので、この教材では扱いません。使う前に、提供する会社の料金のページで確かめてください。

| 道筋 | 何をするか | 良い点 | デメリット | 向いている目的 |
|---|---|---|---|---|
| A. クラウドの用意された環境（Isaac Launchable） | 設定済みの環境をクラウドに立て、ブラウザだけで使う | 手元の PC の性能を問わない。導入の作業がほとんど無い | 時間に応じた料金がかかる。環境の中身は用意されたものに限られ、細かい構成は選びにくい | まず触ってみる、手引きを順に試す |
| B. クラウドの GPU の計算機を借りる | クラウドの計算機に Isaac Sim のコンテナを入れ、画面を手元に送って使う | 構成を自分で決められる。大きな GPU も選べる | Linux とコンテナの操作が要る。通信口の設定を誤ると、画面の送信が外から見える（5節） | 自分の場面やロボットで、ある程度長く使う |
| C. 別の計算機を使う | 職場・研究室などにある、要件を満たす Linux の計算機に SSH で入り、画面を手元に送る | 料金が時間で増えない。手元のデータの近くで動かせる | 要件を満たす計算機が身近にあることが前提 | 継続して開発する |
| D. Isaac Sim を使わずに学ぶ | Isaac Lab 3.0 を Isaac Sim なしで動かす（Newton の物理など）、または別のシミュレータを使う | Isaac Sim の重い要件を避けられる | Isaac Sim の RTX の描画・ROS 2 とのつなぎ・ストリーミングなど、Isaac Sim の機能は使えない。GPU の要件は使う版の文書で確かめる必要がある | 強化学習の方策の学習、物理の挙動の理解 |

### A. クラウドの用意された環境（Isaac Launchable）

Isaac Launchable は、Isaac Sim と Isaac Lab を手軽に試すための、設定済みの環境です。NVIDIA のクラウドの GPU のサービス（NVIDIA Brev）の上で提供されています。使うには Brev のアカウントが要ります。

公式の手引きによれば、環境を立てた後は、すべてブラウザの中で操作します。1つのタブではプログラムの編集と実行の画面（VS Code）が開き、もう1つのタブに、送られてきた Isaac Sim の画面が映ります。手元の PC には、ブラウザのほかに何も入れません。

### B. クラウドの GPU の計算機を借りる

Isaac Sim の公式の文書は、クラウドで動かす手引きとして、NVIDIA Brev のほか、AWS・Azure・Google Cloud・Tencent Cloud・Alibaba Cloud・Volcano Engine・Baidu Cloud の各社向けのページを用意しています。どれも基本の形は同じで、次の3段です。

1. RT コアのある GPU の付いた Linux の計算機を借りる（Brev の手引きの例は、L40S の GPU を1枚）。
2. その計算機で、Isaac Sim のコンテナを動かす（4節）。
3. Isaac Sim の画面を、ストリーミングで手元の PC に送る（5節）。

### C. 別の計算機を使う

要件を満たす Linux の計算機が身近にあるなら、公式の文書の「リモートのワークステーション」の手引きの形が使えます。その計算機に SSH（暗号化された遠隔操作の仕組み）で入り、画面の無い形で Isaac Sim のコンテナを動かし、ストリーミングで画面を手元に送ります。B のクラウドの計算機を、手元の計算機に置き換えた形です。

### D. Isaac Sim を使わずに学ぶ

第2章の8節で見たとおり、Isaac Lab 3.0 の多くの使い方は、Isaac Sim なしで動きます（Newton の物理と描画など）。強化学習で歩き方や腕の動かし方を学ばせる、という目的なら、この道で Isaac Lab の考え方（環境・報酬・並列の学習）を身につけられます。Isaac Lab は、多数の環境を GPU の上で並列に動かすことで学習を速くする道具なので、実用には GPU が要ると考えてください。Isaac Sim なしで動かすときの GPU の要件は、確認日の時点で読んだ文書には見つからなかったので、使う版の文書で確かめてください。

ほかのシミュレータ（MuJoCo・Gazebo など）の特徴と選び方は、[`topics/simulator.md`](../topics/simulator.md) にまとめています。

### どれを選ぶか

目的が「Isaac Sim で何ができるかを、自分の目で一通り見たい」なら、**A（Isaac Launchable）から始める**のが、準備の手間が最も少ない道です。デメリットは、使った時間だけ料金がかかることと、用意された環境の外の構成（自分のロボットのモデルを大量に持ち込むなど）には向かないことです。目的が「強化学習の方策を作りたい」で、手元に Isaac Sim の要件に届かない GPU があるなら、D が料金のかからない道です（その GPU で動くかは、使う版の文書で確かめます）。目的が「自分のロボットの開発を続ける」なら、いずれ B か C で、自分で構成を決めた環境が要ります。

## 4. コンテナで動かす形

B と C の道筋では、Isaac Sim を**コンテナ**（アプリと、それが動くのに要る部品を1つにまとめ、ほかの環境から切り離して動かす仕組み。Docker が代表）として動かします。公式のコンテナの手引きの要点は次のとおりです。

- Isaac Sim のコンテナのイメージは、NVIDIA のコンテナの配布の場所（NGC）から取得する。確認日の時点の例は `nvcr.io/nvidia/isaac-sim:6.2.0`。
- 計算機の側に、Docker と、コンテナから GPU を使えるようにする NVIDIA Container Toolkit が要る。
- 画面の無い形で起動し、画面はストリーミングで送る。

```bash
docker pull nvcr.io/nvidia/isaac-sim:6.2.0
```

**期待する結果**（公式の文書の記述から想定。未検証）: イメージの各層の取得の進み具合が表示され、最後に取得の完了と、イメージの名前（`nvcr.io/nvidia/isaac-sim:6.2.0`）が表示されます。失敗する主な原因は、ネットへの接続、保存の領域の不足です。

起動のコマンドには、GPU・ネットワーク・保存の場所の指定が多く入ります。版ごとに変わるので、使う版の公式のコンテナの手引きのコマンドを使ってください。

## 5. ストリーミングと安全

**ストリーミング**は、遠くの計算機で動いている Isaac Sim の画面を、ネットワーク越しに手元に送り、手元のキーボードとマウスの操作を送り返す仕組みです。Isaac Sim は WebRTC（ブラウザなどで映像を送るための標準の仕組み）で画面を送ります。手元の側は、Windows・macOS・Linux 向けのストリーミングのアプリ（Isaac Sim WebRTC Streaming Client）を入れて受け取ります。手元の側に強力な GPU は要りません。Brev の手引きの形では、Chromium 系のブラウザで受け取る方法も示されています。

ストリーミングには、知っておくべき安全上の注意があります。公式の文書によれば:

- ストリーミングは、**私的な、信頼できるネットワークで使う前提**で作られている。
- 画面を送る通信口には、**認証（誰がつないでいるかの確認）も暗号化も無い**。
- 公開のネットワークから使う場合は、認証と暗号化を足す仕組み（リバースプロキシ）を前に置く。クラウドの計算機では、通信口を**自分の PC の IP アドレスからだけ**開ける。

使う通信口は、確認日の時点の文書で、TCP の 49100（接続の取り決め）と UDP の 47998（映像）です。Docker Compose で起動し、ブラウザで受け取る形では、さらに TCP の 8210 を使います（この形を動かす計算機は、Ubuntu か DGX Spark に限られます）。クラウドの計算機の通信口の設定（ファイアウォール）で、これらを「どこからでも」開けると、Isaac Sim の画面と操作が、ネット上の誰からでも届く状態になります。

## 6. まとめ

- Isaac Sim の要件で特に重いのは、「RT コアのある GPU」（条件。要件に挙がるのは NVIDIA の RTX の GPU）と「GPU のメモリ 16 GB 以上」（最小の要件）。Jetson は要件に無い。
- 手元の GPU は `nvidia-smi` で確かめる。
- 手元で動かせないときの道筋は、A. Isaac Launchable（ブラウザだけ）、B. クラウドの GPU の計算機、C. 別の計算機、D. Isaac Sim を使わない学習（Isaac Lab＋Newton など）。料金は提供する会社のページで確かめる。
- ストリーミングには認証も暗号化も無い。通信口は自分の IP アドレスからだけ開ける。

次は [第4章 Isaac Sim を始める](04-starting-isaac-sim.md) です。手元で Isaac Sim を動かさない人も、6節の画面の見方から先は、読み物として Isaac Sim で何ができるかをつかむのに使えます。Thor へ進む場合は [第5章 Jetson Thor の基礎](05-jetson-thor.md) です。

## 出典

この章の説明は、次の資料を読んで、このリポジトリの言葉で書いたものです（文章・図の転載はしていません）。確認日はすべて 2026-12-04 です。

- 要件の表と注意: [Isaac Sim の要件のページ](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/requirements.html)
- クラウドで動かす手引きの一覧: [Cloud Deployment](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/install_cloud.html)
- Isaac Launchable: [Isaac Launchable Deployment](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/install_advanced_cloud_setup_launchable.html)・[isaac-launchable のリポジトリ](https://github.com/isaac-sim/isaac-launchable)
- NVIDIA Brev: [NVIDIA Brev Deployment](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/install_advanced_cloud_setup_brev.html)
- 別の計算機: [Remote Workstation Deployment](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/install_advanced_remote_setup.html)
- コンテナ: [Container Installation](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/install_container.html)
- ストリーミング: [Livestream Clients](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/manual_livestream_clients.html)
- Isaac Lab 3.0 と Newton: [Isaac Lab のリリースの一覧（GitHub）](https://github.com/isaac-sim/IsaacLab/releases)
