---
title: Pwntools 小总结
date: 2026-12-01 20:07:16
tags: [crypto, 学习笔记, 其他]
categories: [学习笔记]
description: "pwntools 相关知识"
mathjax: true
---

## 什么是 pwntools？

`pwntools` 是一个基于 Python 的 CTF 辅助开发框架，提供了丰富的网络通信、数据处理和程序交互接口，对于 Crypto 来说其最主要的用途是与远程服务器进行交互。

安装：

```cmd
pip install pwntools
```

导入：

```python
from pwn import *
```

如果使用 SageMath，也可以在 `.sage` 文件中直接使用 pwntools：

```sage
from pwn import *
```

## 建立远程连接

### remote 远程连接

`remote()` 用于建立与远程服务器的 TCP 连接。

基本语法：

```python
io = remote(host, port)
```

例如：

```python
io = remote('127.0.0.1', 9999)
```

参数：

- `host`：服务器 IP 地址或域名。
- `port`：服务器端口。

连接建立后，返回一个 Tube 对象，后续可以通过这个对象进行数据发送和接收。

例如：

```python
io = remote('challenge.example.com', 12345)
io.sendline(b'hello')
data = io.recvline()
print(data)
```

### 设置超时时间

```python
io = remote('127.0.0.1', 9999, timeout=5)
```

表示连接对象的默认超时时间为 5 秒。

也可以在连接建立后修改：

```python
io.settimeout(10)
```

超时主要用于防止程序无限等待。

超时不一定代表服务器断开连接，也可能只是服务器暂时没有发送数据。

### 关闭连接

```python
io.close()
```

关闭当前连接。

### 本地与远程切换

有时题目提供本地服务端程序，也提供远程服务器。

可以使用：

```python
from pwn import *

if args.REMOTE:
    io = remote('127.0.0.1', 9999)
else:
    io = process(['python3', 'server.py'])
```

运行：

```cmd
python exp.py
```

连接本地服务。

```cmd
python exp.py REMOTE
```

连接远程服务。

## 发送数据与接受数据

### send

发送指定的字节序列。

```python
io.send(b'hello')
```

实际发送 `hello` ，不会自动添加换行符。

例如：`io.send(b'123')` 发送的是三个字节 `b'\x31\x32\x33'` 。

### sendline

发送数据，并在末尾自动添加换行符 `\n`。

```python
io.sendline(b'hello')
```

相当于：

```python
io.send(b'hello\n')
```

如果服务器使用 Python 的 `input()` 接收数据，通常需要发送换行符，因此经常使用 `sendline()`。

### sendafter

先接收数据，直到出现指定内容，再发送数据。

```python
io.sendafter(b'Input:', b'123')
```

等价于：

```python
io.recvuntil(b'Input:')
io.send(b'123')
```

不会自动添加换行符。

### sendlineafter

先接收数据，直到出现指定内容，再发送一行数据。

```python
io.sendlineafter(b'Input:', b'123')
```

等价于：

```python
io.recvuntil(b'Input:')
io.sendline(b'123')
```

### sendlines

依次发送多行数据。

```python
io.sendlines([
    b'123',
    b'456',
    b'789'
])
```

相当于：

```python
io.sendline(b'123')
io.sendline(b'456')
io.sendline(b'789')
```

### 发送整数

错误写法：

```python
io.sendline(123456)
```

因为 `sendline()` 需要接收字节序列。

正确写法：

```python
io.sendline(str(123456).encode())
```

如果服务器要求十六进制字符串：

```python
num = 255

io.sendline(hex(num)[2:].encode())
```

发送内容为 `ff` 。

`hex(num)` 会产生 `0x` 前缀，`[2:]` 用于去掉此前缀。

### 发送原始字节

如果服务器要求发送二进制数据，而不是数字的文本表示：

```python
data = b'\x01\x02\x03\x04'

io.send(data)
```

这与发送：

```python
io.sendline(data.hex().encode())
```

完全不同。

前者发送 4 个原始字节，后者发送 8 个 ASCII 字符 `01020304`，并附加换行符。

---

### recv

基本语法：

```python
data = io.recv(n)
```

接收最多 n 个字节。

例如：

```python
data = io.recv(1024)
print(data)
```

可能得到：`b'n = 123456789\n'`

`recv(1024)` 不保证返回 1024 个字节。

TCP 是字节流协议，不保证一次发送对应一次接收。

例如服务器：

```python
conn.send(b'hello')
conn.send(b'world')
```

客户端可能一次接收到：

```python
b'helloworld'
```

也可能分多次接收到：

```python
b'hello'
b'world'
```

因此，不能将 `recv()` 的一次返回理解为服务器的一次发送。

### recvn

基本语法：

```python
data = io.recvn(n)
```

作用：接收指定数量的字节。

例如：

```python
data = io.recvn(16)
```

会等待累计接收到 16 字节后再返回。

适用场景：服务器明确规定发送固定长度的数据。

如果超时或连接关闭导致数据不足，可能返回未完成结果或抛出异常，应根据实际情况检查。

### recvline

接收一行数据，默认以 `\n` 作为结束标志。

```python
data = io.recvline()
```

例如服务器发送：

```python
n = 123456789
e = 65537
c = 987654321
```

可以写成：

```python
n_line = io.recvline()
e_line = io.recvline()
c_line = io.recvline()
```

接收到的内容通常是：

```python
b'n = 123456789\n'
b'e = 65537\n'
b'c = 987654321\n'
```

默认会保留换行符。

可以使用：

```python
data = io.recvline().strip()
```

去除两端空白字符。

也可以：

```python
data = io.recvline(keepends=False)
```

不保留行结束符。

### recvuntil

基本语法：

```python
data = io.recvuntil(delim)
```

接收数据，直到出现指定内容。

例如服务器：

```python
Welcome!

n = 123456789
e = 65537
c = 987654321

Please input your answer:
```

可以使用：

```python
data = io.recvuntil(b'Please input your answer:')
```

接收到的数据包含结束标志。

如果不需要结束标志：

```python
data = io.recvuntil(
    b'Please input your answer:',
    drop=True
)
```

`drop=True` 表示丢弃结束标志。

常用参数：

```python
io.recvuntil(b'Input:', timeout=5, drop=True)
```

- `delim`：指定结束标志。
- `timeout`：等待超时时间。
- `drop`：是否丢弃结束标志。

如果没有接收到结束标志，函数可能等待到超时。

### recvregex

根据正则表达式接收数据，直到匹配成功。

```python
data = io.recvregex(rb'n = \d+')
```

例如：

```python
data = io.recvregex(rb'flag\{.*?\}')
```

适合根据特定格式获取数据。

### recvrepeat

持续接收数据，直到指定时间内没有新数据到达，或者连接结束。

```python
data = io.recvrepeat(2)
```

表示持续接收，直到连续等待 2 秒没有新数据到达。

它不代表一定能接收到服务器未来所有数据。

### clean

清理当前已经到达的接收缓冲区数据。

```python
data = io.clean()
```

也可以指定超时时间：

```python
data = io.clean(0.5)
```

适用于清理已经到达但不需要的数据。

### unrecv

将数据重新放回接收缓冲区。

```python
data = io.recv(5)

io.unrecv(data)
```

之后再次接收时，可以重新读取这部分数据。

## 常见调试与异常处理

### debug 日志

```python
context.log_level = 'debug'
```

可以查看发送的数据，接收的数据，网络交互过程。

其他级别：

```python
context.log_level = 'info'
context.log_level = 'warning'
context.log_level = 'error'
```

### log 日志函数

```python
log.info('正在连接服务器')
log.success('计算成功')
log.warning('出现警告')
log.error('发生错误')
```

例如：

```python
log.info(f'n = {n}')
log.info(f'e = {e}')
log.info(f'c = {c}')

log.success(f'answer = {answer}')
```

### try-except

网络连接和数据接收可能出现异常。

可以使用：

```python
try:
    io = remote('127.0.0.1', 9999)

    data = io.recvline()

    print(data)

except EOFError:
    log.warning('服务器关闭了连接')

except Exception as e:
    log.error(str(e))

finally:
    if 'io' in locals():
        io.close()
```

### 连接超时

```python
io = remote('127.0.0.1', 9999, timeout=10)
```

如果接收操作超时，需要检查：

- 是否等待了错误的结束标志。
- 服务器是否还没有发送数据。
- 是否需要先发送某个参数。
- 是否网络连接不稳定。

## 常见错误

| 错误                     | 常见原因                   | 解决方法               |
| ------------------------ | -------------------------- | ---------------------- |
| `TypeError`              | 发送了 str 或 int          | 转换成 bytes           |
| `EOFError`               | 服务器关闭连接             | 检查交互流程           |
| `TimeoutError`           | 等待数据超时               | 检查结束标志           |
| `ConnectionRefusedError` | 目标端口没有服务           | 检查 IP 和端口         |
| `AttributeError`         | 正则匹配失败后调用 group   | 检查数据格式           |
| `UnicodeDecodeError`     | 字节序列无法按指定编码解码 | 使用正确编码或错误处理 |
