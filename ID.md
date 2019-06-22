## Server ID, Room ID

serverのidはint型でserver間でユニークな2byteの範囲の数値を16bit左にシフトする

roomのidはint型で2byteの範囲のserver内でユニークな数値にserverのidとの論理積をとる

```go
server := 0b1 << 16 // 0b10000000000000000
room := 0b1 | server // 0b10000000000000001
```

## Client ID, Object ID

clientのidはint型でroom内でユニークな2byteの範囲の数値を16bit左にシフトする

objectのidはint型で2byteの範囲のclient内でユニークな数値にclientのidとの論理積をとる

```go
client := 0b1 << 16 // 0b10000000000000000
object := 0b1 | client // 0b10000000000000001
```

objectのidからobjectを生成したclientのidを取り出すにはobjectのidと(1<<16)-1の論理和をとる
```go
client := object & ((1<<16)-1) // 0b10000000000000000
```