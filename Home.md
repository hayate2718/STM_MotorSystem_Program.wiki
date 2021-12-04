# このwikiについて
このモータシステムではモータをどのように制御しているか<br>
このモータシステムの使用方法<br>
命令セット<br>
機能の追加補助のための脳みその中身垂れ流しを記述しとく
# STM_MotorSystemについて
このモータシステムはA3921を用いたモータドライバと一体型のフィードバック付きモータコントロールシステムである。<br>
MCUのクロックは12MHzの振動子をPLLで6倍にし、72MHzで動いている。<br>
モータシステムとホストMCU間のインタフェースにはボーレート1MbpsのCAN通信を用いて、高速かつ通信の信頼性を高めている。<br>
制御周期は速度制御が1msec、トルク制御が0.1msecである。それぞれの詳しい制御方法は[モータ制御アルゴリズム](https://github.com/hayate2718/STM_MotorSystem_Program/wiki/%E3%83%A2%E3%83%BC%E3%82%BF%E5%88%B6%E5%BE%A1%E3%82%A2%E3%83%AB%E3%82%B4%E3%83%AA%E3%82%BA%E3%83%A0)を参照。<br>
速度フィードバックを得るためのエンコーダには直行エンコーダ(Quadrature Encoder)を用いている。A相B相の両方を用いているため、単相での使用は想定していない。<br>
4bitsのスライドスイッチを用いて、モータシステムにIDを付与している。詳しくは[CAN通信からの制御](https://github.com/hayate2718/STM_MotorSystem_Program/wiki/CAN%E9%80%9A%E4%BF%A1%E3%81%8B%E3%82%89%E3%81%AE%E5%88%B6%E5%BE%A1)を参照<br>
ホスト側MCUプログラムについては[STM_MotorController_Program](https://github.com/hayate2718/STM_MotorController_Program)を参考にしてください。<br>
MCUへの書き込みはSTlinkV3miniを想定しています。他のデバッガだと、ピンの大きさが合わないかも

# デバッグ環境
|||
|----|----|
|ホストMCU|STM32F303ヌクレオボード|
|CANトランシーバ|MCP2562|
|エンコーダ|AMT102|
|データ送信間待ち時間|1 msec|
|バッテリ|3セルLi-poバッテリ|
|モータ|タミヤ540ギヤードモータ75:1|
|モータ定数|データシートに載っていないため計算値|
|電流センサIC|MLX91221(双方向50A)|