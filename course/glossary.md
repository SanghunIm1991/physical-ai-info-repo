# 用語集

この教材（[`course/`](README.md)）に出てくる用語の短い説明です。詳しい説明は、「章」の列の章にあります。説明の冒頭の「元の語」は、用語を覚える手がかりとして、元の英単語とその短い意味、略語なら元の綴りを示したものです。製品名などで元の語の意味がはっきりしないものは、元の語を書いていません。

## 計算機とハードウェア

| 用語 | 説明 | 章 |
|---|---|---|
| Jetson Thor | 元の語: Thor〈北欧神話の雷の神の名〉。ロボットに載せて AI を動かすための NVIDIA の計算機。部品（T5000・T4000）として売られる。より小さな T3000・T2000 は 2027 年の第1四半期に出る予定 | 第5章・第8章 |
| Jetson Orin | Jetson Thor の前の世代の Jetson。JetPack 6 系で使われてきた（JetPack 7.2 からは Thor と同じ土台に移れる）。AGX Orin・Orin NX などの部品がある | 第5章・第8章 |
| IGX Thor | Jetson Thor と互換の、産業・医療向けの NVIDIA の計算機。部品の IGX T5000 は Jetson T5000 と互換で、機能安全のための独立した安全用の処理装置を持つ | 第8章 |
| 開発キット | Jetson の部品に、キャリアボード・電源・SSD などを付けて、すぐ使えるようにした一式。Jetson AGX Thor 開発キットは T5000 を使う | 第5章 |
| キャリアボード | 元の語: carrier〈運ぶもの〉＋ board〈基板〉。Jetson の部品を差して使う基板。電源・端子・カメラの接続口を持つ | 第5章 |
| RT コア | 元の語: RT は Ray Tracing〈光線の追跡〉の略。光線が物体に当たって跳ね返る計算を速く行う、NVIDIA の GPU の専用の回路。Isaac Sim に必須 | 第2章・第3章 |
| GPU のメモリ（VRAM） | 元の語: VRAM は Video Random Access Memory の略。GPU が計算に使うメモリ。Isaac Sim は最小の要件として 16 GB 以上を求める | 第3章 |
| MIG | 元の語: Multi-Instance GPU の略。1つの GPU を、互いに干渉しない複数の区画に分ける仕組み。Thor の T5000 では JetPack 7.2 の時点で技術の試用の扱い | 第5章 |
| Holoscan Sensor Bridge | カメラなどのセンサーを Ethernet でつなぎ、データを GPU のメモリへ直接送る仕組み | 第5章 |
| DGX Spark | NVIDIA の Arm の小型の計算機。Arm の計算機で Isaac Sim に対応するのは、確認日の時点でこれだけ | 第3章 |
| NVMe | 元の語: Non-Volatile Memory Express の略。高速な SSD をつなぐ規格。Thor の開発キットは NVMe の SSD に OS を入れる | 第5章 |

## 数値の形式と性能

| 用語 | 説明 | 章 |
|---|---|---|
| FP4・FP8・FP16 | 元の語: FP は floating point〈浮動小数点〉の略、数字はビット数。数値を表すビット数が少ないほど、計算が速くメモリも少ないが、精度は下がる | 第5章 |
| TFLOPS | 元の語: tera floating-point operations per second〈1 秒あたりの浮動小数点の計算の回数。tera は「兆」〉の略。計算の性能の目安。数値の形式によって値が変わる | 第5章 |
| 量子化 | 元の語: quantization〈連続の量を、とびとびの値で表すこと〉。モデルの数値を短いビット数で表して、速くし、メモリを減らす手法 | 第6章 |
| NVFP4 | NVIDIA の 4 ビットの浮動小数点の形式。Thor の GPU が対応する | 第6章 |

## ソフトウェアの土台

| 用語 | 説明 | 章 |
|---|---|---|
| JetPack | Jetson の土台のソフトウェアの一式。OS（Jetson Linux）と、CUDA・TensorRT などの計算の部品を含む。Thor は JetPack 7 系 | 第5章 |
| Jetson Linux | Jetson 用の OS。JetPack 7.2 では Ubuntu 24.04 が土台 | 第5章 |
| SBSA | 元の語: Server Base System Architecture の略。Arm のサーバーの標準の構成。Thor の JetPack 7 はこれに沿う | 第5章 |
| CUDA | NVIDIA の GPU で計算するための土台 | 第5章 |
| TensorRT | 学習したモデルを、その GPU 向けに最適化した「エンジン」に変えて実行する道具。エンジンは作った GPU の世代（アーキテクチャ）に合わせたもので、ほかの世代の GPU では作り直す | 第5章・第6章 |
| TensorRT Edge-LLM | LLM と VLM を Jetson のような機器の上で効率よく動かすための、オープンソースの C++ の SDK | 第6章 |
| vLLM | LLM・VLM をサーバーとして動かす、広く使われるオープンソースの道具 | 第6章 |
| ONNX | 元の語: Open Neural Network Exchange〈開かれた、ニューラルネットワークの受け渡し〉の略。ネットワークの形を、道具の間で受け渡すための共通の形式 | 第6章・第7章 |
| SDK | 元の語: Software Development Kit〈ソフトウェアの開発の道具一式〉の略 | 第5章 |
| Yocto | 機器向けの Linux を、必要な部品だけで組み立てる仕組み。Hexagon の事例では、OS の再現性と安全のために使われる | 第8章 |
| コンテナ | 元の語: container〈入れ物〉。アプリと、それが動くのに要る部品を1つにまとめ、ほかの環境から切り離して動かす仕組み。Docker が代表 | 第3章・第5章 |
| NVIDIA Container Toolkit | コンテナから GPU を使えるようにする道具 | 第3章・第5章 |
| NGC | NVIDIA の、コンテナやモデルの配布の場所 | 第3章・第5章 |
| `nvpmodel`・`jetson_clocks`・`tegrastats` | Jetson の電力のモードを選ぶ道具、クロックを最大に固定する道具、使用状況と電力を表示する道具 | 第5章 |

## シミュレーション

| 用語 | 説明 | 章 |
|---|---|---|
| Isaac Sim | 元の語: Sim は simulation〈模擬〉の略。NVIDIA のロボット向けのシミュレータ。Omniverse の上で動く | 第2章 |
| OpenUSD | 元の語: USD は Universal Scene Description〈汎用の場面の記述〉の略。3D の場面を記述する形式。Isaac Sim の場面の土台 | 第2章 |
| ステージ | 元の語: stage〈舞台〉。OpenUSD で、今開いている場面の全体 | 第2章 |
| プリム | 元の語: prim（OpenUSD の用語集の定義は「USD の主な入れ物の要素」）。ステージの中の1つ1つの要素 | 第2章 |
| PhysX | NVIDIA の物理エンジン。Isaac Sim の物理の計算に使われる | 第2章 |
| Newton | GPU で動く物理エンジン。Isaac Lab 3.0 で、Isaac Sim なしで使える物理の1つ | 第2章・第3章 |
| Omniverse・Omniverse Kit | Omniverse は、3D の仮想の世界を作るための NVIDIA のライブラリと道具の集まり。Kit は、その上のアプリケーションを組み立てる土台で、Isaac Sim は Kit の上に作られている | 第2章 |
| 関節機構 | 元の語: articulation〈関節でつながること〉。関節でつながった剛体の組。ロボットはこれとして扱われる | 第2章 |
| 拡張 | 元の語: extension〈付け足し〉。Isaac Sim の機能を足す部品 | 第2章 |
| OmniGraph | 処理を箱と線でつないで組み立てる、Omniverse の仕組み | 第2章 |
| Replicator | Isaac Sim で、学習用のデータ（画像と正解のラベル）を合成するための拡張と道具の集まり | 第2章 |
| ROS 2 Bridge | Isaac Sim と ROS 2 のソフトウェアをつなぐ拡張 | 第2章 |
| LiDAR | 元の語: Light Detection and Ranging〈光による検出と距離の測定〉の略。レーザーで周りの物までの距離を測るセンサー | 第2章 |
| IMU | 元の語: Inertial Measurement Unit〈慣性の計測の装置〉の略。加速度と角速度を測るセンサー | 第2章 |
| ストリーミング | 元の語: streaming〈流し続けること〉。遠くの計算機の画面を、ネットワーク越しに手元に送り続ける仕組み。Isaac Sim のストリーミングには認証も暗号化も無い | 第3章 |
| WebRTC | 元の語: Web Real-Time Communication〈Web の実時間の通信〉の略。ブラウザなどで映像を送るための標準の仕組み | 第3章 |
| Isaac Launchable | Isaac Sim と Isaac Lab を、ブラウザだけで試せる、クラウドの設定済みの環境 | 第3章 |
| シェーダーのキャッシュ | 元の語: shader〈陰影を付けるもの〉＋ cache〈すぐ使えるように取っておく場所〉。GPU で描画の計算を行う小さなプログラム（シェーダー）を、手元の GPU 向けに用意して保存したもの。Isaac Sim の初回の起動が遅いのは、これを作るため | 第4章 |
| Compatibility Checker | 元の語: compatibility〈互換性〉＋ checker〈調べるもの〉。手元の計算機が Isaac Sim の要件を満たすかを、項目ごとに色で示す、Isaac Sim に付属のアプリ | 第3章・第4章 |
| 使用許諾（EULA） | 元の語: EULA は End User License Agreement〈最終の利用者の使用許諾の契約〉の略。Isaac Sim を使う前に同意を求められる | 第4章 |
| ビューポート | 元の語: viewport〈のぞき窓〉。Isaac Sim の画面の中央の、場面の 3D の映像を映す部分 | 第4章 |
| 剛体・衝突の形 | 元の語: rigid body〈硬い物体〉・collider〈ぶつかるもの〉。剛体は、形の変わらない物体として質量などを持つ性質。衝突の形は、ほかの物とぶつかるための形。見た目だけの物は、この2つを足して初めて重力で落ち、ほかの物とぶつかる | 第2章・第4章 |
| Physics Inspector | 元の語: inspector〈調べる人〉。ロボットの関節の範囲・硬さ・減衰を調べ、変える、Isaac Sim の道具 | 第4章 |
| Script Editor | 元の語: script〈台本。転じて短いプログラム〉＋ editor〈編集するもの〉。Isaac Sim の中で Python のコードを書いて実行する窓。拡張の形の開発を手軽に試せる | 第4章 |
| 単体の Python | 元の語: standalone〈単独で立つ〉。Python のプログラムの中で Isaac Sim を起動し、物理と描画の1刻みを自分で進める開発の方法 | 第4章 |
| ヘッドレス | 元の語: headless〈頭の無い〉。画面を出さずにアプリを動かすこと | 第4章 |
| ホットリロード | 元の語: hot〈動いている最中の〉＋ reload〈読み込み直し〉。アプリを動かしたまま、保存したコードの変更をその場で反映すること | 第4章 |
| Robotics Examples | Isaac Sim の画面から開ける、拡張として作られた例の一覧 | 第4章 |
| MobilityGen | 移動ロボットを走らせてデータを集める、Isaac Sim の上の道具の集まり | 第4章 |

## 学習とモデル

| 用語 | 説明 | 章 |
|---|---|---|
| Isaac Lab | ロボットの学習（強化学習・模倣学習）のための NVIDIA の枠組み。多数の仮想のロボットを GPU で同時に動かす | 第2章・第6章 |
| 方策 | 元の語: policy〈方針〉。観測から動作を決める規則。強化学習ではネットワークとして学ばせる | 第6章 |
| VLA | 元の語: Vision-Language-Action〈映像・言語・動作〉の略。映像と言葉の指示から、動作を出すモデル | 第6章・第10章 |
| VLM | 元の語: Vision-Language Model〈映像と言語のモデル〉の略。映像と言葉を扱い、言葉で答えるモデル | 第6章・第10章 |
| Isaac GR00T | NVIDIA の、人型ロボットなどに向けた VLA | 第6章・第7章 |
| LEAPP | 元の語: Lightweight Export Annotations for Policy Pipelines の略。Isaac Lab の方策を、観測の作り方と行動の変換まで含めて書き出す道具 | 第6章・第7章 |
| ドメインランダム化 | 元の語: domain〈領域〉＋ randomization〈無作為にすること〉。学習のとき、物理や見た目の条件をばらつかせ、実機の差に強くする手法 | 第7章 |
| 刻み（ステップ） | 元の語: step〈一歩〉。制御やシミュレーションの1回分の時間。VLA は、この先の複数の刻みの動作をまとめて出す（Isaac GR00T N1.7 は 40 刻み分） | 第6章・第7章 |
| 開ループ・閉ループ | 元の語: open loop〈開いた輪〉・closed loop〈閉じた輪〉。モデルの出力が次の入力に戻らない評価と、戻る（モデルの動作で場面が変わる）評価 | 第7章 |
| 模倣学習 | 元の語: imitation〈まね〉＋ learning〈学習〉。人が見せたお手本の動きをまねて、動作を学ぶ方法 | 第1章・第2章・第8章 |

## ロボットのソフトウェアと開発の進め方

| 用語 | 説明 | 章 |
|---|---|---|
| ROS 2 | 元の語: ROS は Robot Operating System の略。ロボットのソフトウェアの部品（ノード）を、トピック（データの流れ）でつなぐ枠組み。Isaac ROS 5 は版 Lyrical Luth に対応 | 第6章 |
| Isaac ROS | ROS 2 で使う、NVIDIA の GPU で速く動くパッケージの集まり | 第6章 |
| Isaac ROS Deploy | LEAPP で書き出した方策を、ROS 2 の上で NVIDIA Triton で推論して動かすパッケージの集まり | 第6章・第7章 |
| Holoscan SDK | センサーのデータを流れとして受け取り、GPU で処理する SDK | 第6章 |
| SIL | 元の語: Software in the Loop〈ソフトウェアを輪の中に入れる〉の略。ロボットのソフトウェアを普通の計算機で動かし、シミュレーションにつないで確かめること | 第2章・第7章 |
| HIL | 元の語: Hardware in the Loop〈ハードウェアを輪の中に入れる〉の略。ロボットに載せる本番の計算機（Jetson など）をシミュレーションにつないで確かめること | 第2章・第7章 |
| 機能安全 | 元の語: functional〈機能の〉＋ safety〈安全〉。機械の故障や誤りが起きても、人に危険が及ばない状態を保つための仕組みと、その設計の考え方。ISO 26262・IEC 61508 などの規格で定められる | 第8章 |
| CI/CD | 元の語: Continuous Integration / Continuous Delivery（または Continuous Deployment）〈継続的な統合・継続的な提供〉の略。変更のたびに自動で試験し、届ける進め方 | 第2章 |
| 合成データ（SDG） | 元の語: SDG は Synthetic Data Generation〈合成のデータの生成〉の略。シミュレーションで作った学習用のデータ | 第2章 |

## 頭脳の置き場所と通信

| 用語 | 説明 | 章 |
|---|---|---|
| LLM | 元の語: Large Language Model〈大規模言語モデル〉の略。大量の文章で学習し、言葉の指示を解釈して答えや計画を作るモデル | 第9章 |
| エッジ | 元の語: edge〈端〉。ネットワークの端にある機器。この教材では、ロボットの上の計算機を指す | 第9章 |
| クラウド | 元の語: cloud〈雲〉。インターネットの向こうにある、事業者の計算機。API で LLM などを使える | 第9章 |
| マイコン | 元の語: microcomputer〈小さな計算機〉の略。この教材では microcontroller（マイクロコントローラ）を指す。CPU・メモリ・入出力を1つのチップにまとめた小さな計算機。モーターやセンサーを決まった周期で動かすのに向くが、LLM の重みを入れられるメモリは持たないのがふつう | 第9章 |
| 計算機の部品（モジュール） | 元の語: module〈組み立ての単位〉。GPU とメモリなどを1枚の小さな基板にまとめ、キャリアボードに差して使う計算機。Jetson の T5000・Orin NX など | 第9章 |
| トークン | 元の語: token〈しるし〉。LLM が文章を扱う単位。語や語の一部に当たる。生成の速さは、1秒に作るトークンの数で表す | 第9章・第10章 |
| TTFT | 元の語: Time to First Token〈最初のトークンまでの時間〉の略。入力を読み終えて、答えを作り始めるまでの時間 | 第9章 |
| 遅れ（レイテンシ） | 元の語: latency〈潜んでいる時間〉。送ってから届くまで、または頼んでから答えが返るまでの時間 | 第9章 |
| 揺らぎ（ジッター） | 元の語: jitter〈小刻みな震え〉。遅れが回ごとにばらつくこと。ロボットの制御では、平均の遅れより問題になりやすい | 第9章 |
| 動作の系列（action chunk） | 元の語: action〈動作〉＋ chunk〈ひとかたまり〉。VLA が一度に出す、数歩から数十歩先までの動作のまとまり。実行の間に次を作れば、推論と通信の遅れを隠せる | 第9章・第10章 |
| Real-Time Chunking | 元の語: real-time〈実時間の〉＋ chunking〈かたまりに分けること〉。動作の系列を実行しながら次の系列を作り、遅れの間に実行される動作を固定して残りを埋め直す手法。研究段階 | 第9章 |
| URLLC | 元の語: Ultra-Reliable and Low-Latency Communications〈超高信頼・低遅延の通信〉の略。5G の用途の1つ。ITU-R の評価のための最低要件では、無線の区間の片道の遅れ 1 ミリ秒 | 第9章 |
| ローカル5G | 通信事業者でない企業や自治体が、自分の建物や土地の中に自ら作る 5G の網 | 第9章 |
| Wi-Fi 7 | Wi-Fi Alliance が 2024-01 に認証を始めた Wi-Fi の世代。複数の帯域を同時に使う MLO（Multi-Link Operation）などを持つ | 第9章 |
| DDS | 元の語: Data Distribution Service〈データの配布のサービス〉の略。ROS 2 が標準で使う通信の仕組み | 第9章 |
| QoS（best-effort・reliable） | 元の語: Quality of Service〈サービスの品質〉の略。ROS 2 の通信の品質の設定。reliable〈確実な〉は届いたことを確かめて再送し、best-effort〈できる限り〉は確かめずに送る | 第9章 |
| WebSocket・ZeroMQ | 計算機の間でデータをやり取りする通信の仕組み。openpi は WebSocket で、Isaac GR00T は ZeroMQ で、モデルのサーバーとロボットをつなぐ | 第9章 |

## VLM・VLA のつなぎ方

| 用語 | 説明 | 章 |
|---|---|---|
| 埋め込み | 元の語: embedding〈はめ込むこと〉。トークンなどを、決まった長さの数のベクトルに変えたもの。LLM はこのベクトルの列で計算する | 第10章 |
| 視覚の符号化器 | 元の語: vision〈視覚〉＋ encoder〈符号に変えるもの〉。画像を小さな区画に分け、区画ごとの特徴をベクトルにするネットワーク | 第10章 |
| 射影の層 | 元の語: projector〈映し出すもの〉。視覚の符号化器などのベクトルを、LLM の埋め込みと同じ長さに変える小さなネットワーク | 第10章 |
| MLP | 元の語: Multi-Layer Perceptron〈多層のパーセプトロン〉の略。線形の層を何段か重ねたネットワーク | 第10章 |
| 動作の頭部 | 元の語: action expert〈動作の専門家〉・action head〈動作の頭〉。VLM の内部の特徴を受け取り、連続の値の動作の系列を作る、VLA の中の別の小さなネットワーク | 第10章 |
| フローマッチング・拡散 | 元の語: flow matching〈流れを合わせること〉・diffusion〈拡散〉。雑音から始めて少しずつ直し、ねらった形のデータ（ここでは動作の系列）を作る生成の手法 | 第10章 |
| ロボットの状態 | 元の語: robot state〈ロボットの状態〉。proprioception〈自己の受容感覚〉とも呼ぶ。関節の角度・グリッパーの開き具合など、ロボットが自分の体について測った値 | 第10章 |
| 正規化 | 元の語: normalization〈標準の形にそろえること〉。学習のデータの統計を使って、値の範囲をそろえること。動かすときも同じ統計を使う | 第10章 |
| 校正 | 元の語: calibration〈目盛りを合わせること〉。各関節の範囲と中央を測り、ロボットの1台ごとのずれをそろえること | 第10章 |
| 逆運動学 | 元の語: inverse〈逆の〉＋ kinematics〈運動学〉。手先の目標の位置と向きから、関節の角度を計算する方法 | 第6章・第10章 |
| 線形の層 | 元の語: linear〈直線の〉＋ layer〈層〉。入力のベクトルに行列を1回掛ける層。ロボットの状態を、LLM の埋め込みと同じ長さに変えるのに使われる | 第10章 |
| 制御器 | 元の語: controller〈制御するもの〉。目標と、センサーで測った値を比べ、その差から、アクチュエータへの指令を計算するソフトウェア。VLA より短い周期で動く | 第10章 |
| PID の制御 | 元の語: PID は Proportional-Integral-Derivative〈比例・積分・微分〉の略。誤差と、その積分・変化から、指令を作る制御の方法 | 第10章 |
| アクチュエータ | 元の語: actuator〈動かすもの〉。モーター・弁など、指令を受けて体を動かす部品 | 第10章 |
| ros2_control | ROS 2 の制御の枠組み。コントローラマネージャが、制御器とハードウェアの部品をつなぎ、読む → 制御器を更新する → 書く、の1周を繰り返す | 第10章 |
| joint_trajectory_controller | 元の語: joint〈関節〉＋ trajectory〈軌道〉＋ controller〈制御器〉。ros2_control の制御器の1つ。関節の軌道の点の間を時間で補間して、複数の関節に実行させる | 第10章 |
| LeRobot | Hugging Face のロボット学習の枠組み。ロボットをつなぐ共通の形（`get_observation()`・`send_action()`）を持ち、SmolVLA などの方策を学習・実行できる | 第7章・第10章 |
| 非同期の推論 | 元の語: asynchronous〈時を合わせない〉＋ inference〈推論〉。動作の実行と次の動作の予測を切り離し、実行の間に次の系列を作る仕組み（SmolVLA） | 第10章 |
