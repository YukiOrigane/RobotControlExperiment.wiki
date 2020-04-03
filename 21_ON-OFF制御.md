## 21.1. 目標の確認
[11_ロボットを動かしてみる](https://github.com/YukiOrigane/RobotControlExperiment/wiki/11_%E3%83%AD%E3%83%9C%E3%83%83%E3%83%88%E3%82%92%E5%8B%95%E3%81%8B%E3%81%97%E3%81%A6%E3%81%BF%E3%82%8B)
や
[12_複雑な入力を入れる](https://github.com/YukiOrigane/RobotControlExperiment/wiki/12_%E8%A4%87%E9%9B%91%E3%81%AA%E5%85%A5%E5%8A%9B%E3%82%92%E5%85%A5%E3%82%8C%E3%82%8B)
では大体入力した通りにロボットが動きました。<br>
しかしこのような決め打ちではフィールドを事前に把握していなければゴールまでロボットを走らせることはできません。<br>
そこでセンサを用いてロボットに状況を判断させます。<br>

## 21.2. ONOFFでライントレース
### 21.2.1. 
ロボットに光センサを搭載させ、ラインに沿って走るライントレースから始めます。<br>
最初は単純に左右のモータをON-OFFさせます。<br>
具体的には、ライン上に光センサがないとき右モータだけを正転させ、ライン上に光センサがあるとき左モータだけを正転させます。<br>
| 光センサの状態 | モータの状態 |
| - | - |
|白（ライン外）|右モータ正転|
|黒（ライン上）|左モータ正転|

### 21.2.2. 準備
それでは準備をしましょう。<br>
フィールドは直線のコースを選びます。<br>
[13_センサの利用](https://github.com/YukiOrigane/RobotControlExperiment/wiki/13_%E3%82%BB%E3%83%B3%E3%82%B5%E3%81%AE%E5%88%A9%E7%94%A8)に従ってロボットの中心から見て(100,0)の位置に光センサを1つ取り付けます。<br>
controller.mを次のように変更します。

```
u = [0.4; 0];
    if value_light_sensor(1,1) >100  % ライン外に光センサがある
        u = [0; 0.4];
    end
    disp(value_range_sensor(1,1));
```

### 21.2.3 実行
実行しましょう。<br>
ラインから離れずにロボットが走ったと思います。<br>

## 演習
- ```u```の中身を変えていろいろ遊んでみましょう。

[前のページ](https://github.com/YukiOrigane/RobotControlExperiment/wiki/14_%E8%B7%9D%E9%9B%A2%E3%82%BB%E3%83%B3%E3%82%B5%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%A6%E3%81%BF%E3%82%88%E3%81%86) | [次のページ](https://github.com/YukiOrigane/RobotControlExperiment/wiki/22_P%E5%88%B6%E5%BE%A1)