# 温湿度センサ(MCP9808)
https://www.switch-science.com/catalog/3986/

```MCP9808.rb
while true
    I2C.write(0x18, 0x08, 0x03)
    ans = I2C.read(0x18,0x05,2)
    a = ans[1] | ((ans[0] & 0x1f)<<8)
    a = (a.to_f)* 0.0625
    puts("ans:"+a.to_s+"\r\n")
    sleep(5)
end
```

# モータードライバ(DRV8830)
https://www.switch-science.com/catalog/2510/

```DRV8830.rb
class Moter
  def init()
    I2C.write(0x62,0x01,0x80)
    I2C.write(0x60,0x01,0x80)
  end
  
  def r(speed,r)
    I2C.write(0x62,0x00,speed+r)
  end
  
  def l(speed,l)
    I2C.write(0x60,0x00,speed+l)
  end

  def control(speed,r,l)
    I2C.write(0x62,0x00,speed+r)
    I2C.write(0x60,0x00,speed+l)
  end
end
```

## インスタンスがどうこう

```DRV8830.rb
class Moter
  def initialize(n)
    @num = n
    I2C.write(0x60+@num,0x01,0x80)
  end

  def control(speed,status)
    I2C.write(0x60+@num,0x00,speed+status)
  end
end
```

# サーボモータードライバ(PCA9685)
https://www.amazon.co.jp/dp/B01D1D0CX2

```PCA9685.rb
$moters = I2C.new()
def module_init()
  $moters.write(0x40, 0xFA, 0x00)
  $moters.write(0x40, 0xFB, 0x00)
  $moters.write(0x40, 0xFC, 0x00)
  $moters.write(0x40, 0xFD, 0x00)
  $moters.write(0x40, 0x01, 0x04)
  $moters.write(0x40, 0x00, 0x01)
  sleep_ms(50)
end

def freq_set()
  $moters.write(0x40, 0x00, 0x11)
  $moters.write(0x40, 0xFE, 0x65)
  $moters.write(0x40, 0x00, 0x01)
  sleep_ms(50)
  $moters.write(0x40, 0x00, 0x81)
end

def m_all_move(angle)
  angle = (angle/180.0*500 + 150).to_i
  $moters.write(0x40, 0xFA, 0x00)
  $moters.write(0x40, 0xFB, 0x00)
  $moters.write(0x40, 0xFC, angle & 0xff)
  $moters.write(0x40, 0xFD, angle >>8)
end

def m_move(ch,angle)
  angle = (angle/180.0*500 + 150).to_i
  $moters.write(0x40, ch*4+6, 0x00)
  $moters.write(0x40, ch*4+7, 0x00)
  $moters.write(0x40, ch*4+8, angle & 0xff)
  $moters.write(0x40, ch*4+9, angle >>8)
end

module_init()
freq_set()
m_all_move(90)
while true
  m_move(6,45)
  m_move(8,135)
  m_move(10,90)
  m_move(11,90)
  sleep(2)
  m_move(6,135)
  m_move(8,45)
  m_move(10,135)
  m_move(11,45)
  sleep(2)
end
```
