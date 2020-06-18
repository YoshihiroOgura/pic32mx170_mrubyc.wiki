# サーミスタ温度センサ
http://wiki.seeedstudio.com/Grove-Temperature_Sensor_V1.2/

※Mathクラスは現在実装されていない。(初期バージョンmruby/c1.4の場合のみ標準対応)

```adc.rb
adc = ADC.new()
adc.ch(7)
temp = 0
while true
  adc.start
  a = adc.read_v
  adc.stop
  a = (3.3 / a)-1
  temp = 1.0/(Math.log(a)/4275+1/298.15)-273.15
  sleep(1)
  puts("ans:" + temp.to_s)
end
```