# Jetson の活用事例

ロボットや機械に Jetson（NVIDIA の、機器に組み込む計算機の製品群）を載せて AI を動かしている事例を、採用した企業と開発元の発表から整理します。中心は Jetson Thor（2025-08 に一般の販売を開始）と、その産業向けの版の IGX Thor で、前の世代の Jetson Orin の事例を補足として添えます。教材の [第7章 Jetson の活用事例](../course/07-jetson-cases.md) は、このファイルで確かめた事実を土台に書いています。

## このファイルの読み方

- **見出しは計算機ごと**に分けています（「Jetson Thor と IGX Thor の事例」と「Jetson Orin の事例（補足）」）。1つの事例で計算機を乗り換えている場合は、新しいほうの見出しに置き、概要に前の計算機を書きます。
- **種類と状態**は [`industry.md`](industry.md) と同じ基準です（`docs/research_procedure.md` の4節）。本番の業務で継続して使われている、または有償のサービスとして提供されているものを「実用」、展示・試作・開発中・導入の計画のものを「試験導入」とします。ロボットそのものが顧客の所で動いていても、Jetson Thor を載せる部分が計画の段階なら「試験導入」です。
- **選び方**: 発表に、Jetson の上で何を動かすか（認識・方策・言語のモデルなど）か、学習・シミュレーションの道具が書かれている事例を選びました。開発元の発表で「採用した」「評価している」と名前が挙がるだけの企業は、下の「名前だけが挙がっている企業」にまとめ、項目にしていません。
- **数字の出どころ**: 性能の向上などの数字は、すべて採用した企業か開発元の発表によるもので、第三者が確かめたものではありません。
- **ほかのファイルとの関係**: Jetson Thor・IGX Thor の製品としての説明は [`nvidia.md`](nvidia.md#jetson-thor)、導入の事例を業界ごとに見る一覧は [`industry.md`](industry.md) にあります。業界の一覧に載っている企業（Boston Dynamics・Agility Robotics など）でも、このファイルでは計算機の観点から別の発表を扱います。

### 名前だけが挙がっている企業

開発元の発表では、次の企業の名前が挙がっています（どの計算機の上で何を動かすかは、その発表には書かれていません）。

- Jetson Thor の一般の販売の開始の発表（2025-08-25）: 早くから採用した企業として Agility Robotics・Amazon Robotics・Boston Dynamics・Caterpillar・Figure・Hexagon・Medtronic・Meta、評価している企業として 1X・John Deere・OpenAI・Physical Intelligence。
- 新しい Jetson Thor の部品の発表（2026-07-15）: Jetson AGX Thor の上で開発を進める企業として 1X・Agile Robots・Amazon Robotics・Boston Dynamics・FANUC・Hitachi・Techman Robot。
- IGX Thor の発表（2025-10-28）: 使っている・採用する企業として Hitachi Rail・Maven Robotics・Diligent Robotics・EndoQuest Robotics・Joby Aviation・SETI Institute、評価している企業として CMR Surgical。

一次情報: [Jetson Thor の一般の販売の開始の発表（2025-08-25）](https://nvidianews.nvidia.com/news/nvidia-blackwell-powered-jetson-thor-now-available-accelerating-the-age-of-general-robotics)・[新しい Jetson Thor の部品の発表（2026-07-15）](https://blogs.nvidia.com/blog/2026/07/15/jetson-thor-robotics-edge-ai-agent/)・[IGX Thor の発表（2025-10-28）](https://blogs.nvidia.com/blog/igx-thor-processor-physical-ai-industrial-medical-edge)（確認日 2026-12-05）

## 一覧

| 項目 | 計算機 | 業界 | 種類 | 状態 | 確認日 |
|---|---|---|---|---|---|
| [FANUC の人をよけるロボット](#fanuc-の人をよけるロボット) | Jetson AGX Orin → Jetson T5000 | 製造業 | 事例 | 試験導入 | 2026-12-05 |
| [Caterpillar の Cat AI Assistant](#caterpillar-の-cat-ai-assistant) | Jetson Thor | 建設業 | 事例 | 試験導入 | 2026-12-05 |
| [Boston Dynamics の Atlas](#boston-dynamics-の-atlas) | Jetson Thor | ロボットの開発元 | 事例 | 試験導入 | 2026-12-05 |
| [Agility Robotics の Digit](#agility-robotics-の-digit) | RTX → Jetson AGX Thor → IGX Thor | ロボットの開発元 | 事例 | 試験導入 | 2026-12-05 |
| [Hexagon の AEON](#hexagon-の-aeon) | Jetson Orin → Jetson Thor・IGX Thor | ロボットの開発元 | 事例 | 試験導入 | 2026-12-05 |
| [Zipline の配送のドローン](#zipline-の配送のドローン) | Jetson Orin NX | 物流 | 事例 | 実用 | 2026-12-05 |
| [SandStar の AI の自動販売機](#sandstar-の-ai-の自動販売機) | Jetson Orin NX | 販売業 | 事例 | 実用 | 2026-12-05 |

## Jetson Thor と IGX Thor の事例

### FANUC の人をよけるロボット

- **概要**: 産業用ロボットの FANUC が、NVIDIA との協業を広げると発表した（2026-05-15）。(1) 前の年の国際ロボット展で見せた「人をよける AI のロボット」（FANUC のオープンなプラットフォームをもとにしたもの。機種は書かれていない）の計算機を、Jetson AGX Orin の部品から Jetson T5000 の部品に替え、AI の計算の性能が 7.5 倍を超えたとしている（FANUC の発表の値。測り方は書かれていない）。人の動きを、より速く、なめらかによけるようになったという。このロボットで動かすモデルやソフトウェアは、発表には書かれていない。(2) 協働ロボット CRX を2台使い、T シャツを畳む作業を、人が CRX を操作して見せたお手本から模倣学習で覚えさせたものを、展示会で実演する予定（Isaac GR00T N を使用）。どの計算機で動かすかは書かれていない。(3) FANUC のロボットのシミュレータ ROBOGUIDE と Isaac Sim のつなぎを強め、Isaac Sim の中でロボットのプログラムを教えて確かめられるようにした。ケーブルの扱いや差し込みの作業では Isaac Lab と Omniverse を使い、強化学習と模倣学習に対応するという。
- **一次情報**: [FANUC の発表（2026-05-15）](https://www.fanuc.co.jp/en/profile/pr/newsrelease/2026/notice20260515.html)
- **種類**: 事例
- **ライセンス**: —
- **状態**: 試験導入（展示した試作のロボットの更新と、作業の実演の予定の発表。製品としての販売は書かれていない）
- **確認日**: 2026-12-05
- **情報源**: 一次

### Caterpillar の Cat AI Assistant

- **概要**: 建設機械の Caterpillar が、2026-01 の CES（米国の家電・技術の展示会）で、小型の油圧ショベル（Cat 306 CR）に載せた音声の AI のアシスタント「Cat AI Assistant」を見せた。アシスタントは Jetson Thor の上で動き、音声の認識と合成は NVIDIA Riva（Nemotron の音声のモデル）、質問の解釈と答えの作成は言語のモデル Qwen3 4B を vLLM で機械の上で動かして行う。開発元の記事は、クラウドへの接続なしに、短い遅れで答えられることを利点に挙げている。機械の動ける範囲を制限する安全の機能（地中の埋設物や頭上の障害物を避ける）も紹介されているが、それが Jetson Thor の上で動くかは書かれていない。工場の設計の検討には、別に Omniverse と OpenUSD のデジタルツインを試している。
- **一次情報**: [NVIDIA の記事（2026-01-07）](https://blogs.nvidia.com/blog/caterpillar-ces-2026/)
- **種類**: 事例
- **ライセンス**: —
- **状態**: 試験導入（展示会の実演と、機能の先行の紹介。販売の時期は書かれていない）
- **確認日**: 2026-12-05
- **情報源**: 一次（開発元の NVIDIA の記事。Caterpillar 自身の発表は読んでいない）

### Boston Dynamics の Atlas

- **概要**: Boston Dynamics が、NVIDIA との協業を広げると発表した（2025-03-18）。電動の人型ロボット Atlas の計算機に Jetson Thor を使い、複数の種類のデータを扱う AI のモデルを、Boston Dynamics の全身の制御器と腕の操作の制御器と組み合わせて動かすという。歩行と器用な手の動きの方策は、Isaac Lab（Isaac Sim と Omniverse の上に作られた学習の枠組み）で学習させている（学習の手法は書かれていない）。Boston Dynamics は Isaac GR00T を早くから使う企業でもあるとしている。両社は、機能安全とセキュリティの作りを含む、計算機の基盤の仕様を一緒に決めているという。
- **一次情報**: [Boston Dynamics の発表（2025-03-18）](https://bostondynamics.com/news/boston-dynamics-expands-collaboration-with-nvidia/)
- **種類**: 事例
- **ライセンス**: —
- **状態**: 試験導入（発表の時点で Atlas は開発中と書かれている）
- **確認日**: 2026-12-05
- **情報源**: 一次

### Agility Robotics の Digit

- **概要**: 人型ロボット Digit（Agility によれば、工場や物流の現場で商用に導入されている。[`industry.md`](industry.md#schaeffler-と-agility-robotics)）の開発元 Agility Robotics は、Digit の全身の制御・腕の操作・認識に深層学習を使い、それぞれに大きな計算が要るとしている。Digit の計算機は、以前の版の NVIDIA の RTX の GPU から、Jetson AGX Thor に移りつつあるという（2025-09）。Jetson Thor で、より大きな方策（腕の操作を、センサーの入力から動作の出力まで1つのモデルで行うもの）と、状況を考えて判断するモデル（reasoning model）をロボットの上で動かし、認識を豊かにし、障害物の把握（nvblox）も試すとしている（2025-08）。学習は、クラウドの GPU と、Isaac Lab での強化学習と物理の計算の部分を替えた確かめ（sim-to-sim）を使う。2026-10-22 には、次の製品 Digit 5 の計算機を IGX Thor（Jetson Thor と互換の、機能安全の仕組みを持つ産業向けの計算機。[`nvidia.md`](nvidia.md#igx-thor)）にそろえ、IGX Thor と NVIDIA の安全の仕組み（Halos）のモデルを、人を見つける安全の仕組みに組み込むと発表した。Digit 5 の先行の提供は 2027 年の前半からの予定。
- **一次情報**: [Agility Robotics の記事（2025-08-25）](https://www.agilityrobotics.com/content/agility-robotics-powering-the-future-of-robotics-with-nvidia-jetson-thor)・[Agility Robotics の記事（2025-09-10）](https://www.agilityrobotics.com/content/agility-robotics-powers-the-future-of-robotics-with-nvidia)・[Agility Robotics の発表（2026-10-22）](https://www.agilityrobotics.com/content/agility-robotics-expands-nvidia-collaboration-as-it-prepares-digit-5-for-commercial-scale)
- **種類**: 事例
- **ライセンス**: —
- **状態**: 試験導入（Agility によれば Digit そのものは顧客の所で使われているが、Jetson Thor・IGX Thor を載せる部分は、確認日の時点で開発と計画の段階。今の Digit の計算機は発表に書かれていない）
- **確認日**: 2026-12-05
- **情報源**: 一次

### Hexagon の AEON

- **概要**: Hexagon のロボットの部門が作る人型ロボット AEON。2025-06 の開発元の記事では、AEON は Jetson Orin の計算機で移動・経路の把握（navigate）・作業を実時間で行い、人のそばで働くための機能安全を得るために IGX Thor へ切り替える計画とされた。2026-03 の Hexagon のロボットの部門の発表は、本文でロボットの名前を挙げていないが、同部門のロボットに Jetson Thor と IGX Thor を使うとし、IGX Thor についてセンサーのデータの速い処理と複数のセンサーのデータの統合を挙げている。2026-06 の開発元の記事は、Hexagon が Jetson Thor を組み込み中で、OS を Yocto（機器向けの Linux を自分で組み立てる仕組み）で作っていると書いている。学習の側では、Isaac Sim で移動・歩行・腕の操作を模擬し、Isaac Lab の強化学習で磨き（2025-06 の記事）、GR00T-Mimic でお手本から動作のデータを増やし、Isaac GR00T N1.5 の追加学習を試している。開発元の記事は、シミュレーションを先に使うことで、歩行の基本の技能を 5〜6 か月ではなく 2〜3 週間で身につけたとしている（開発元の記事の値）。
- **一次情報**: [NVIDIA の記事（2025-06-17）](https://blogs.nvidia.com/blog/hexagon-robotics-ai-software-aeon-humanoid)・[Hexagon の発表（2026-03-16）](https://robotics.hexagon.com/industrial-autonomy-hexagon-robotics-nvidia-physical-ai/)・[NVIDIA の記事（2026-06-01）](https://blogs.nvidia.com/blog/jetson-agentic-ai-physical-world/)
- **種類**: 事例
- **ライセンス**: —
- **状態**: 試験導入（工場と倉庫での試験の導入を予定と書かれている。2026-03 の発表は現在形だが、本番の業務で続けて使っている記述は無い。顧客の所で動いている台数は書かれていない）
- **確認日**: 2026-12-05
- **情報源**: 一次

## Jetson Orin の事例（補足）

Jetson Orin は Thor の前の世代で、JetPack 6 系で使われてきました（JetPack 7.2 からは、Orin も Thor と同じ土台に移れます。教材の第4章の2節）。量産の機器で使われている例として載せます。

### Zipline の配送のドローン

- **概要**: 医薬品・食品・小売の品物をドローンで届ける Zipline は、配送のドローンに Jetson Orin NX を載せ、複数のセンサーのデータの統合、周りの状況の把握、安全な航行を実時間で行っている。OS は Yocto で自分用に組み立てている。
- **一次情報**: [NVIDIA の記事（2026-06-01）](https://blogs.nvidia.com/blog/jetson-agentic-ai-physical-world/)
- **種類**: 事例
- **ライセンス**: —
- **状態**: 実用（配送のドローンで使っていると書かれている）
- **確認日**: 2026-12-05
- **情報源**: 一次（開発元の NVIDIA の記事。Zipline 自身の発表は読んでいない）

### SandStar の AI の自動販売機

- **概要**: 小売の SandStar は、AI の自動販売機と店舗の運営に Jetson Orin NX を使い、画像の認識、言語のモデルによる客とのやり取り、作業の手順が守られているかの監視を、30 を超える国で行っている。NVIDIA のエージェントの仕組み（NemoClaw）も使っている。メモリの使い方を約 40% 詰め、16 GB の機器から 8 GB の機器へ移せたという（SandStar の報告として開発元の記事に載った値。詰めた方法は書かれていない）。
- **一次情報**: [NVIDIA の記事（2026-06-01）](https://blogs.nvidia.com/blog/jetson-agentic-ai-physical-world/)
- **種類**: 事例
- **ライセンス**: —
- **状態**: 実用（30 を超える国の運営で使っていると書かれている）
- **確認日**: 2026-12-05
- **情報源**: 一次（開発元の NVIDIA の記事。SandStar 自身の発表は読んでいない）
