# im920s
http://akizukidenshi.com/catalog/g/gM-13566/

```im920s.rb
UART.new(19200)
while true
  UART.puts("TXDA " + (23).to_s + "\r\n")
  sleep(5)
end
```