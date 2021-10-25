# CAN通信命令セット

IDが小さいほどCANバス上で優先順位が高い。

|ID|Order|Data Type|Note|
|---|---|---|---|
|0x710|SET_VELOCITY|float(32bits)|速度指令値[rad/s]|
|0x720|SET_VELOCITY_P|float(32bits)|速度制御比例ゲイン|
|0x730|SET_VELOCITY_I|float(32bits)|速度制御積分ゲイン|
|0x740|SET_VELOCITY_D|float(32bits)|速度制御微分ゲイン|
||||
|0x750|SET_TORQUE|float(32bits)|トルク指令値|
|0x760|SET_TORQUE_P|float(32bits)|トルク制御比例ゲイン|
|0x770|SET_TORQUE_I|float(32bits)|トルク制御積分ゲイン|
|0x780|SET_TORQUE_D|float(32bits)|トルク制御微分ゲイン|
||||
|0x610|SET_VOLTAGE|float(32bits)|モータ電源電圧（バッテリ電圧）|
|0x620|SET_PPR|float(32bits)|メンタルエンコーダの分解能|
|0x630|SET_KT|float(32bits)|トルク定数,逆起電力定数[1/(rpm/v/60*2*3.141592)]|
|0x640|SET_CURRENT_LIMIT|float(32bits)|電流最大値|
|0x650|SET_ADC_GAIN|float(32bits)|電流センサICのゲイン[V/A]|
||||
|0x510|SET_COAST|float(32bits)|モータ端子(ハイインピーダンス)|
|0x520|SET_RESET|float(32bits)|実装予定,A3921のリセット|
||||
|0x410|GET_VELOCITY|float(32bits)|現在の速度取得|
|0x420|GET_VELOCITY_P|float(32bits)|実装予定|
|0x430|GET_VELOCITY_I|float(32bits)|実装予定|
|0x440|GET_VELOCITY_D|float(32bits)|実装予定|
||||
|0x450|GET_TORQUE_P|float(32bits)|実装予定|
|0x460|GET_TORQUE_I|float(32bits)|実装予定|
|0x470|GET_TORQUE_D|float(32bits)|実装予定|
|0x480|GET_CURRENT|float(32bits)|現在の電流を取得|
||||
|0x310|GET_FF1_STATE|float(32bits)|実装予定,A3921のFF1状態取得|
|0x320|GET_FF2_STATE|float(32bits)|実装予定,A3921のFF2状態取得|
||||
|0x010|SYSTEM_INIT|float(32bits)|システム初期化命令|
|0x020|SYSTEM_START|float(32bits)|システム開始命令|
|0x030|MOTOR_SYSTEM_STOP|float(32bits)|システム停止命令|
||||
|0x040|ALERT_FF1|float(32bits)|実装予定,ホストMCUにFF1を知らせる|
|0x050|ALERT_FF2|float(32bits)|実装予定,ホストMCUにFF2を知らせる|
|0x060|ALERT_FF1_FF2|float(32bits)|実装予定,ホストMCUにFF1、FF2を知らせる|