# im920s
http://akizukidenshi.com/catalog/g/gM-13566/

## 文字列送信

```im920s.rb
UART.new(19200)
while true
  UART.puts("TXDA " + (23).to_s + "\r\n")
  sleep(5)
end
```


## 文字列受信

```im920s.rb
UART.new(19200)
while true
  puts(UART.gets())
  sleep(5)
end
```