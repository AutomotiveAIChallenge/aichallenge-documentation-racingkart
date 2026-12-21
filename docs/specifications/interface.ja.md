# インターフェース

## 参加者の提出物の入出力 { #participant-io }

参加者の提出物（`aichallenge_submit`）から見た、主な入力と出力です。提出物の中のノードどうしでやり取りするトピックは、ここに挙げていないものも自由に使えます。

### 入力

| トピック | 型 | 送り元 |
| -------- | -- | ------ |
| `/sensing/imu/imu_raw` | `sensor_msgs/msg/Imu` | AWSIM・車両 |
| `/sensing/gnss/nav_sat_fix` | `sensor_msgs/msg/NavSatFix` | AWSIM・車両 |
| `/sensing/lidar/scan` | `sensor_msgs/msg/LaserScan` | AWSIM・車両 |
| `/sensing/camera/image_raw` | `sensor_msgs/msg/Image` | AWSIM・車両 |
| `/vehicle/status/velocity_status` | `autoware_auto_vehicle_msgs/msg/VelocityReport` | AWSIM・車両 |
| `/vehicle/status/steering_status` | `autoware_auto_vehicle_msgs/msg/SteeringReport` | AWSIM・車両 |
| `/vehicle/status/gear_status` | `autoware_auto_vehicle_msgs/msg/GearReport` | AWSIM・車両 |
| `/control/control_mode_selector/control_mode` | `autoware_auto_vehicle_msgs/msg/ControlModeReport` | 運転モードセレクタ（現在の運転モード） |
| `/localization/kinematic_state` | `nav_msgs/msg/Odometry` | `ekf_localizer`（※） |
| `/localization/acceleration` | `geometry_msgs/msg/AccelWithCovarianceStamped` | `twist2accel`（※） |
| `/tf`、`/tf_static` | `tf2_msgs/msg/TFMessage` | `robot_state_publisher` など（※） |

- ※ Autoware 標準のノードです。ソースは `aichallenge_submit` にはありませんが、Autoware のイメージに含まれているパッケージを、提出物の `reference.launch.xml` が起動しています。提出物の一部として使用できます。主なトピックだけを挙げています。
- 使用できるセンサは部門によって異なります。利用できないセンサの情報から作られたトピックも使用禁止です。たとえば `/localization/kinematic_state` は GNSS から作られるので、GNSS を使えない部門では使えません。大会のルールを確認してください。

### 出力

| トピック | 型 | 送り先 |
| -------- | -- | ------ |
| `/control/control_mode_selector/auto/control_cmd` | `autoware_auto_control_msgs/msg/AckermannControlCommand` | 運転モードセレクタ。運転モードに応じて車両に送られます |
| `/control/control_mode_selector/auto/gear_cmd` | `autoware_auto_vehicle_msgs/msg/GearCommand` | 運転モードセレクタ。運転モードに応じて、車両が止まっているときだけ車両に送られます |

- **`/control/command/control_cmd` と `/control/command/gear_cmd` には直接 publish しないでください。** これらは運転モードセレクタの出力です。直接 publish すると、手動走行に切り替えたときに自動と手動の指令が混ざります（[運転モードセレクタ](#control-mode-selector)）。
- **運転モードの切り替えに関わるトピックにも publish しないでください。** 運転モードの切り替えは、ゲームコントローラまたはキーボードで行います（[手動走行の方法](../development/manual-driving.ja.md)）。運転モードは手動走行の記録に使われるので、`/control/control_mode_selector/control_mode_request`（切り替えの要求）と `/control/control_mode_selector/control_mode`（現在の運転モード）に、参加者のノードから publish することは禁止です。`/control/control_mode_selector/manual/control_cmd` と `/control/control_mode_selector/manual/gear_cmd`（手動走行の指令）も同様です。
- 運転モードセレクタの自動側の入力は 1 つです。複数の制御ノードを併用する場合は、提出物の中で 1 つにまとめてから publish してください。
- 実車では、提出物の `reference.launch.xml` が起動する `raw_vehicle_cmd_converter` が、運転モードセレクタの出力を車両の指令に変換します。手動走行の指令もこのノードを通ります。launch を書き換えるときも、このノードは起動したままにしてください。

### 以前の大会からの変更

運転モードセレクタの導入により、制御指令とギア指令の出力先が変わりました。以前の出力先に publish している場合は、書き換えてください。

| 指令 | 以前 | 現在 |
| ---- | ---- | ---- |
| 制御指令 | `/control/command/control_cmd` | `/control/control_mode_selector/auto/control_cmd` |
| ギア指令 | `/control/command/gear_cmd` | `/control/control_mode_selector/auto/gear_cmd` |

## ドメインID名前空間

本大会ではマルチ車両対応のため、ROS 2のドメインID機能を使用してトピックの名前空間を分離しています。

| ドメインID | 用途 |
| ---------- | ---- |
| 0          | AWSIM（シミュレータ） |
| 1〜4       | 各車両 |

AWSIMは各車両のドメイン（1〜4）に直接接続し、それぞれのドメインでセンサデータや車両ステータスをPublishし、制御コマンドをSubscribeします。これによりシミュレータと各車両間の通信を実現しています。通常の開発（単一車両）では、ドメインIDを意識する必要はありません。

## AWSIMとAutoware間の主要トピック通信

以下のシーケンス図は、AWSIMとAutoware間のトピック通信の流れを示しています。AWSIMは各車両のドメイン（Domain N）に直接接続し、Autoware側のトピック名でセンサデータ・ステータスをPublish、制御コマンドをSubscribeします。

```mermaid
sequenceDiagram
    participant AWSIM as AWSIM
    participant Autoware as Autoware<br/>(Domain N)

    Note over AWSIM,Autoware: センサデータ（AWSIM → Autoware）
    AWSIM->>Autoware: /sensing/gnss/nav_sat_fix
    AWSIM->>Autoware: /sensing/imu/imu_raw
    AWSIM->>Autoware: /sensing/lidar/scan

    Note over AWSIM,Autoware: 制御コマンド（AWSIM ← Autoware）
    Autoware->>AWSIM: /control/command/control_cmd

    Note over AWSIM,Autoware: AWSIMステータス・コマンド
    AWSIM->>Autoware: /awsim/status
    AWSIM->>Autoware: /awsim/state
    Autoware->>AWSIM: /awsim/cmd
    Autoware->>AWSIM: /vehicle/status/explain
```

## トピック一覧

### 車両インターフェース

| Interface    | Name                                 | Type                                                     |
| ------------ | ------------------------------------ | -------------------------------------------------------- |
| Publisher    | `/vehicle/status/control_mode`       | `autoware_auto_vehicle_msgs/msg/ControlModeReport`       |
| Subscription | `/control/command/control_cmd`       | `autoware_auto_control_msgs/msg/AckermannControlCommand` |
| Subscription | `/control/command/actuation_cmd`     | `tier4_vehicle_msgs/msg/ActuationCommandStamped`         |
| Publisher    | `/vehicle/status/actuation_status`   | `tier4_vehicle_msgs/msg/ActuationStatusStamped`          |
| Publisher    | `/vehicle/status/velocity_status`    | `autoware_auto_vehicle_msgs/msg/VelocityReport`          |
| Publisher    | `/vehicle/status/steering_status`    | `autoware_auto_vehicle_msgs/msg/SteeringReport`          |
| Subscription | `/control/command/gear_cmd`          | `autoware_auto_vehicle_msgs/msg/GearCommand`             |
| Publisher    | `/vehicle/status/gear_status`        | `autoware_auto_vehicle_msgs/msg/GearReport`              |

### 運転モードセレクタ（手動走行と自動走行の切り替え） { #control-mode-selector }

AWSIM と実車が受ける `/control/command/control_cmd` と `/control/command/gear_cmd` は、運営が用意した運転モードセレクタ（`control_mode_selector`）が出します。運転モードセレクタは、自動走行の指令と手動走行の指令のどちらを車両に送るかを、運転モードに応じて切り替えます。シミュレーションと実車で同じ仕組みです。

```mermaid
flowchart LR
    CTRL["参加者の制御ノード<br/>（mpc など）"] -->|"/control/control_mode_selector/auto/control_cmd<br/>/control/control_mode_selector/auto/gear_cmd"| SEL["control_mode_selector"]
    JOY["ゲームコントローラ / キーボード"] --> MAN["manual_controller"]
    MAN -->|"/control/control_mode_selector/manual/control_cmd<br/>/control/control_mode_selector/manual/gear_cmd<br/>/control/control_mode_selector/control_mode_request"| SEL
    SEL -->|"/control/command/control_cmd<br/>/control/command/gear_cmd"| VEH["AWSIM / 実車"]
    SEL -->|"/control/control_mode_selector/control_mode"| MODE["RViz・記録"]
```

**参加者の制御ノードは、`/control/control_mode_selector/auto/control_cmd` に publish してください。** `/control/command/control_cmd` に直接 publish すると、手動走行に切り替えたときに自動と手動の指令が混ざります。サンプルの制御ノード（mpc、pure_pursuit、tiny_lidar_net、pilot_net）は、`aichallenge_submit_launch/launch/control/*.launch.xml` の remap で `auto` に出しています。運転モードセレクタは、`/control/command/control_cmd` に自分以外の publisher が居ると、`COMMAND CONFLICT:` で始まる警告ログを 1 秒おきに出します。

| 運転モード | 操舵 | 加減速 | ギア |
| ---------- | ---- | ------ | ---- |
| 自動（`AUTONOMOUS`） | 自動 | 自動 | 自動 |
| ステアのみ自動（`AUTONOMOUS_STEER_ONLY`） | 自動 | 手動 | 手動 |
| 手動（`MANUAL`） | 手動 | 手動 | 手動 |

表は、車両に送られる指令がどちらから来るかを表します。「自動」は参加者の制御ノード、「手動」はゲームコントローラやキーボードによる手動走行です。

- 運転モードの切り替えは、ゲームコントローラまたはキーボードで行います（[手動走行の方法](../development/manual-driving.ja.md)）。参加者のノードから切り替えることは禁止です。
- 起動時の運転モードは、シミュレーションでは自動、実車では手動です。
- ギア指令は、車両が止まっているとき（車速の絶対値が 0.5 m/s 未満）だけ車両に送られます。動いているあいだのギア指令は捨てられ、止まったあとにも反映されません。
- 運転モードは `/control/control_mode_selector/control_mode` に 20 Hz で出ます。RViz の速度表示の下にも表示されます。

| Interface    | Name                                          | Type                                                     |
| ------------ | --------------------------------------------- | -------------------------------------------------------- |
| Subscription | `/control/control_mode_selector/auto/control_cmd` | `autoware_auto_control_msgs/msg/AckermannControlCommand` |
| Subscription | `/control/control_mode_selector/auto/gear_cmd` | `autoware_auto_vehicle_msgs/msg/GearCommand`             |
| Subscription | `/control/control_mode_selector/manual/control_cmd`    | `autoware_auto_control_msgs/msg/AckermannControlCommand` |
| Subscription | `/control/control_mode_selector/manual/gear_cmd`       | `autoware_auto_vehicle_msgs/msg/GearCommand`             |
| Subscription | `/control/control_mode_selector/control_mode_request`  | `autoware_auto_vehicle_msgs/msg/ControlModeReport`       |
| Publisher    | `/control/control_mode_selector/control_mode`          | `autoware_auto_vehicle_msgs/msg/ControlModeReport`       |
| Publisher    | `/control/command/control_cmd`                | `autoware_auto_control_msgs/msg/AckermannControlCommand` |
| Publisher    | `/control/command/gear_cmd`                   | `autoware_auto_vehicle_msgs/msg/GearCommand`             |

ゲームコントローラやキーボードでの操作方法は[手動走行の方法](../development/manual-driving.ja.md)を参照してください。

詳細は、リポジトリの [docs/spec/control-mode-selector.md](https://github.com/AutomotiveAIChallenge/aichallenge-racingkart/blob/main/docs/spec/control-mode-selector.md) を参照してください。

### センサ

| Interface | Name                                 | Type                                          |
| --------- | ------------------------------------ | --------------------------------------------- |
| Publisher | `/sensing/gnss/nav_sat_fix`          | `sensor_msgs/msg/NavSatFix`                   |
| Publisher | `/sensing/imu/imu_raw`               | `sensor_msgs/msg/Imu`                         |
| Publisher | `/sensing/lidar/scan`                | `sensor_msgs/msg/LaserScan`                   |
| Publisher | `/sensing/camera/image_raw`          | `sensor_msgs/msg/Image`                       |
| Publisher | `/sensing/camera/camera_info`        | `sensor_msgs/msg/CameraInfo`                  |

### シミュレーション管理

AWSIMが各車両のドメイン（N=1〜4）で直接やり取りするトピックです。

| Interface    | Name                                | Type                             |
| ------------ | ----------------------------------- | -------------------------------- |
| Publisher    | `/awsim/status`                     | `std_msgs/msg/Float32MultiArray` |
| Publisher    | `/awsim/state`                      | `std_msgs/msg/String`            |
| Subscription | `/awsim/control_mode_request_topic` | `std_msgs/msg/Bool`              |
| Subscription | `/awsim/cmd`                        | `std_msgs/msg/Float32MultiArray` |
| Subscription | `/vehicle/status/explain`           | `std_msgs/msg/String`            |

### 管理トピック（ドメイン0）

AWSIMの全体管理に使用されるトピックです。通常の開発では意識する必要はありません。

| Interface    | Name                       | Type                             |
| ------------ | -------------------------- | -------------------------------- |
| Publisher    | `/admin/awsim/state`       | `std_msgs/msg/String`            |
| Subscription | `/admin/awsim/start`       | `std_msgs/msg/Bool`              |
| Subscription | `/admin/awsim/reset`       | `std_msgs/msg/Empty`             |

## トピック詳細

各トピックのメッセージフィールドの詳細です。

- **制御コマンド**: [`control_cmd`](#controlcommandcontrol_cmd) / [`actuation_cmd`](#controlcommandactuation_cmd)
- **車両ステータス**: [`actuation_status`](#vehiclestatusactuation_status) / [`velocity_status`](#vehiclestatusvelocity_status) / [`steering_status`](#vehiclestatussteering_status) / [`gear_status`](#vehiclestatusgear_status)
- **センサ**: [`gnss`](#sensinggnssnav_sat_fix) / [`imu`](#sensingimuimu_raw) / [`lidar`](#sensinglidarscan) / [`camera`](#sensingcameraimage_raw)
- **シミュレーション**: [`awsim/status`](#awsimstatus) / [`awsim/state`](#awsimstate) / [`awsim/cmd`](#awsimcmd) / [`admin/awsim/state`](#adminawsimstate)

### `/control/command/control_cmd`

| Name                                | Description          |
| ----------------------------------- | -------------------- |
| stamp                               | メッセージの送信時刻 |
| lateral.stamp                       | 未使用               |
| lateral.steering_tire_angle         | 目標操舵角 (rad)     |
| lateral.steering_tire_rotation_rate | 未使用               |
| longitudinal.stamp                  | 未使用               |
| longitudinal.speed                  | 未使用               |
| longitudinal.acceleration           | 目標加速度 (m/s²)    |
| longitudinal.jerk                   | 未使用               |

### `/control/command/actuation_cmd`

AWSIM環境ではAWSIMが `/control/command/control_cmd` を直接受信するため未使用です。実車では `raw_vehicle_cmd_converter` ノードが自動的に `/control/command/control_cmd` を `/control/command/actuation_cmd` に変換します

| Name                  | Description                 |
| --------------------- | --------------------------- |
| header.stamp          | メッセージの送信時刻        |
| header.frame_id       | 未使用                      |
| actuation.accel_cmd   | アクセル指示値 (0.0 〜 1.0) |
| actuation.brake_cmd   | ブレーキ指示値 (0.0 〜 1.0) |
| actuation.steer_cmd   | タイヤ角指示値 (rad)        |

### `/vehicle/status/actuation_status`

実車のみで使用されるステータスです。AWSIM環境ではpublishされません。実車では `raw_vehicle_cmd_converter` ノードがアクチュエータの現在値として入力に使用します

| Name                  | Description                 |
| --------------------- | --------------------------- |
| header.stamp          | データの取得時刻            |
| header.frame_id       | 未使用                      |
| status.accel_status   | アクセル現在値 (0.0 〜 1.0) |
| status.brake_status   | ブレーキ現在値 (0.0 〜 1.0) |
| status.steer_status   | タイヤ角現在値 (rad)        |

### `/vehicle/status/velocity_status`

| Name                  | Description              |
| --------------------- | ------------------------ |
| header.stamp          | データの取得時刻         |
| header.frame_id       | フレームID (`base_link`) |
| longitudinal_velocity | 縦速度                   |
| lateral_velocity      | 横速度                   |
| heading_rate          | 角速度                   |

### `/vehicle/status/steering_status`

| Name                | Description      |
| ------------------- | ---------------- |
| stamp               | データの取得時刻 |
| steering_tire_angle | 操舵角           |

### `/control/command/gear_cmd`

| Name    | Description          |
| ------- | -------------------- |
| stamp   | メッセージの送信時刻 |
| command | ギアの種類 (1: NEUTRAL、2: DRIVE、20: REVERSE) |

### `/vehicle/status/gear_status`

| Name   | Description      |
| ------ | ---------------- |
| stamp  | データの取得時刻 |
| report | ギアの種類       |

### `/sensing/gnss/nav_sat_fix`

GNSSセンサからの測位情報です。`racing_kart_gnss_poser`ノードがNavSatFixメッセージを車両座標系の姿勢に変換します。

| Name                  | Description                       |
| --------------------- | --------------------------------- |
| header.stamp          | データの取得時刻                  |
| header.frame_id       | フレームID                        |
| latitude              | 緯度（度）                        |
| longitude             | 経度（度）                        |
| altitude              | 高度（m）                         |
| position_covariance   | 位置の共分散                      |

### `/sensing/imu/imu_raw`

| Name                | Description             |
| ------------------- | ----------------------- |
| header.stamp        | データの取得時刻        |
| header.frame_id     | フレームID (`imu_link`) |
| orientation         | 方位                    |
| angular_velocity    | 角速度                  |
| linear_acceleration | 加速度                  |

### `/sensing/lidar/scan`

2D LiDARセンサからのスキャンデータです。

| Name                | Description                    |
| ------------------- | ------------------------------ |
| header.stamp        | データの取得時刻               |
| header.frame_id     | フレームID (`lidar`)           |
| angle_min           | スキャン開始角度（rad）        |
| angle_max           | スキャン終了角度（rad）        |
| angle_increment     | 角度分解能（rad）              |
| range_min           | 最小検出距離（m）              |
| range_max           | 最大検出距離（m）（25m）       |
| ranges              | 距離データ配列（750点）        |

### `/sensing/camera/image_raw`

カメラからのRGB画像データです。

| Name                | Description            |
| ------------------- | ---------------------- |
| header.stamp        | データの取得時刻       |
| header.frame_id     | フレームID (`camera_optical_link`) |
| height              | 画像の高さ（px）（256）  |
| width               | 画像の幅（px）（384）    |
| encoding            | エンコーディング形式（`bgr8`） |
| data                | 画像データ             |

### `/sensing/camera/camera_info`

カメラの内部パラメータ情報です。

| Name                | Description            |
| ------------------- | ---------------------- |
| header.stamp        | データの取得時刻       |
| header.frame_id     | フレームID             |
| height              | 画像の高さ（px）       |
| width               | 画像の幅（px）         |
| k                   | カメラ内部行列（3x3）  |
| d                   | 歪み係数               |

### `/awsim/status`

シミュレーションの各種状態を取得するトピックです。`Float32MultiArray`型で、以下の9つのフィールドを持ちます。

| インデックス | 値              | 説明                                       |
| ------------ | --------------- | ------------------------------------------ |
| 0            | sessionTime     | 残りセッション時間（秒、カウントダウン）   |
| 1            | lapCount        | 現在のラップ数                             |
| 2            | thisLapTime     | 現在のラップタイム（秒）                   |
| 3            | section         | 現在のセクション番号                       |
| 4            | timeScale       | シミュレーションのタイムスケール           |
| 5            | boostRemaining  | 残りブースト使用回数                       |
| 6            | isBoosting      | ブースト中フラグ (1.0=ブースト中 / 0.0)    |
| 7            | slowRemaining   | 残りの Slow 使用回数（使えない状況で無視された発動では減りません） |
| 8            | isSlowing       | Slow を受けているフラグ (1.0=他車の Slow で 10 km/h に制限中 / 0.0) |

### `/awsim/state`

車両ごとのシミュレーション状態を示す文字列トピックです。以下の状態値が配信されます。

| 状態値     | 説明                                 |
| ---------- | ------------------------------------ |
| Spawned    | 車両がスポーンされた                 |
| Grounded   | 車両が地面に接地した                 |
| Ready      | 車両の準備が完了した                 |
| Start      | 走行開始                             |
| Finish     | 走行終了（規定周回数に到達）         |

### `/awsim/cmd`

AWSIMへコマンドを送るトピックです。`Float32MultiArray`型で、以下のフィールドを持ちます。

| インデックス | 値           | 説明                                                 |
| ------------ | ------------ | ---------------------------------------------------- |
| 0            | boostCommand | `1.0`以上に立ち上げるとターボブーストを発動。再発動するためには、一度`0.0`にしてから再度`1.0`に立ち上げてください。 |
| 1            | slowCommand  | `1.0`以上に立ち上げると Slow（減速）を発動し、自車以外の全車両を10秒間 10 km/h に制限（10 km/h を超えている車両はアクセルを踏んでいても約 2.9 m/s² で減速し、約 2 秒で 10 km/h まで落ちます。10 km/h 以下の走行とブレーキは変わりません）。立ち上げの扱いは index 0 と同じです。使用条件は[ルール](../competition/sw-class.ja.md)を参照してください。使えない状況では無視され、回数は減りません（残り回数は `/awsim/status` の index 7）。 |

```bash
# ブースト
ros2 topic pub --once /awsim/cmd std_msgs/msg/Float32MultiArray "{data: [1.0, 0.0]}"
ros2 topic pub --once /awsim/cmd std_msgs/msg/Float32MultiArray "{data: [0.0, 0.0]}"
# Slow
ros2 topic pub --once /awsim/cmd std_msgs/msg/Float32MultiArray "{data: [0.0, 1.0]}"
ros2 topic pub --once /awsim/cmd std_msgs/msg/Float32MultiArray "{data: [0.0, 0.0]}"
```

### `/vehicle/status/explain`

自動運転プログラムの「いまの状況」の説明を文字列で送ると、**その車両自身の画面の最下端に1行**で表示されます。他の車両の画面には表示されません。

- 最後に受信してから5秒間表示されます。新しい文字列を受信すると上書きされます。
- 最大80文字です。超えた分は `…` で省略されます。
- 空文字を送ると、すぐに消えます。
- QoS は reliable・transient_local で publish してください。rclcpp / rclpy の既定（volatile）では QoS が合わず、表示されません（`ros2 topic pub` は既定で transient_local です）。
- 以前の `/awsim/speech` から名前が変わりました。

```bash
ros2 topic pub --once /vehicle/status/explain std_msgs/msg/String "{data: '前の車を追い抜きます'}"
```

![awsim_speech](../assets/awsim_speech.jpg)

左下（P3）の画面の最下端に状況説明が表示された例です。

### `/admin/awsim/state`

シミュレーション全体の状態を示す管理用トピックです（ドメイン0）。

| 状態値      | 説明                               |
| ----------- | ---------------------------------- |
| SelectMode  | モード選択画面                     |
| PlayStart   | プレイ開始                         |
| Ready       | 準備完了                           |
| WaitStart   | 開始待ち                           |
| Start       | シミュレーション開始               |
| Finish      | シミュレーション終了               |
| LapComplete | ラップ完了                         |
| FinishAll   | 全車両完了                         |
| Terminate   | 終了処理                           |
