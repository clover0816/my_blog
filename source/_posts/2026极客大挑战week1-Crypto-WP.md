---
title: 2026极客大挑战week1 Crypto WP
date: 2026-12-02 21:22:55
tags: [crypto, WP]
categories: [WP]
description: "2026极客大挑战week1 Crypto WP"
mathjax: true
---

## 哈基米与大狗嚼

题目中给出了一个明文 "今晚宵禁后，老地方的喷泉边，我有话想跟你说。别让白猫的人发现，我会甩开黑犬的", 看代码:

```py
import os
from Crypto.Cipher import AES
from secret import romio, juliet

key = os.urandom(16)
nonce = b"dormitory"

c1 = AES.new(key, AES.MODE_CTR, nonce=nonce).encrypt(romio)
c2 = AES.new(key, AES.MODE_CTR, nonce=nonce).encrypt(juliet)
print("c1 =", c1.hex())
print("c2 =", c2.hex())

'''
c1 = a4e14923db8d0dec3d81c67217a049d67186b74d636f00416cfca384d50ed9bf23afe315b1663adfa7393b267daff8b5219dedb3d03a21f721f2bc371cbc0c669a13b1a2221d8263a0fa5172adeab519a415d6e1f43af1d726ea8b7293da2c51ab8efc454a16947762b36ce1f1f08b4d5633d31ff1
c2 = a8da4220dea70ed4318ec7721d8c4bdf579dba42556c045eaa39432034e85048f7220ff836bfdc5175d182d984201059965111212e6a49c256b8a8717c825c3eb675ecaa61409b2cd3da091ab9a9ed1ac449c6bfa92387a524
'''
```

CTR模式加密, 但是是同一个 nonce, 则可以将 $c_1, c_2$ 进行异或, 从而消去密钥流, 得到 $m_1$ 的前面部分和 $m_2$ 的异或(因为这里 $m_1$ 的长度大于 $m_2$), 而现在我们又知道了 $m_1$, 因此可以得到 $m_2$, 发现 $m_2$ 中有 flag.

```py
from Crypto.Cipher import AES
nonce = b"dormitory"

c1 = bytes.fromhex('a4e14923db8d0dec3d81c67217a049d67186b74d636f00416cfca384d50ed9bf23afe315b1663adfa7393b267daff8b5219dedb3d03a21f721f2bc371cbc0c669a13b1a2221d8263a0fa5172adeab519a415d6e1f43af1d726ea8b7293da2c51ab8efc454a16947762b36ce1f1f08b4d5633d31ff1')
c2 = bytes.fromhex('a8da4220dea70ed4318ec7721d8c4bdf579dba42556c045eaa39432034e85048f7220ff836bfdc5175d182d984201059965111212e6a49c256b8a8717c825c3eb675ecaa61409b2cd3da091ab9a9ed1ac449c6bfa92387a524')
n = min(len(c1), len(c2))
x = bytes(a ^^ b for a, b in zip(c1[:n], c2[:n]))
m1 = "今晚宵禁后，老地方的喷泉边，我有话想跟你说。别让白猫的人发现，我会甩开黑犬的"
m1 =  m1.encode('utf-8')
m2 = bytes(a ^^ b for a, b in zip(x[:n], m1[:n]))
print(m2.decode('utf-8'))

# SYC{black_dog_and_white_cat}
```

## Quadratic Shadow

题目代码:

```py
from sage.all import ZZ, is_prime
from hashlib import sha256

flag = b"?"
m = bytes(flag)

p = 115792089237316195423570985008687907853269984665640564039457584007913129639319


x = ZZ(int.from_bytes(
    sha256(b"quadratic-shadow-secret").digest(),
    "big"
) % (p - 1) + 1)


c = (x * x) % p


key = sha256(str(x).encode()).digest()
ct = bytes(
    m[i] ^ key[i % len(key)]
    for i in range(len(m))
)

print("p =", p)
print("c =", c)
print("ct =", ct.hex())



assert is_prime(p)
assert p % 4 == 3
assert pow(int(x), 2, int(p)) == int(c)


#data
"""p = 115792089237316195423570985008687907853269984665640564039457584007913129639319
c = 115099552378053773561600805027724127595796638481650476626999444767493861143197
ct = a37cc37e731f166ebcfaf0e005858cb90c443de1cdc5c22ea390adc358dedc96c07ac56471130a"""
```

很简单的题, 可以知道 $p, key, ct$, 那进行异或就可以了.

```py
from Crypto.Util.number import *
import gmpy2
import libnum
from hashlib import sha256
p = 115792089237316195423570985008687907853269984665640564039457584007913129639319
c = 115099552378053773561600805027724127595796638481650476626999444767493861143197
ct = 'a37cc37e731f166ebcfaf0e005858cb90c443de1cdc5c22ea390adc358dedc96c07ac56471130a'

x = ZZ(int.from_bytes(
    sha256(b"quadratic-shadow-secret").digest(),
    "big"
) % (p - 1) + 1)
ctmp = (x * x) % p
key = sha256(str(x).encode()).digest()
assert(ctmp == c)
ct = bytes.fromhex(ct)
m = bytes(
    ct[i] ^^ key[i % len(key)]
    for i in range(len(ct))
)
print(m)

# SYC{quadratic_residue_Cryp0_1s_S0_Easy}
```

## Paper Trail

题目代码:

```py
#!/usr/bin/env python3
import argparse
import json
from pathlib import Path
import random
import re
import secrets
import sys

P = 257

def seal(message, key):
    if len(message) != len(key) or len(key) % 2 != 1:
        raise ValueError("an odd tape and equally long key are required")
    ciphertext = [(m + k) % P for m, k in zip(message, key)]
    receipt = [(key[i] + key[(i + 1) % len(key)]) % P
               for i in range(len(key))]
    return ciphertext, receipt

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--flag-file", type=Path, default=Path(__file__).resolve().with_name("flag.txt"))
    ap.add_argument("--out", type=Path, default=Path(__file__).resolve().with_name("data"))
    ap.add_argument("--seed", type=int, help="private reproducibility input for testing only")
    args = ap.parse_args()
    secret = args.flag_file.read_bytes().rstrip(b"\r\n")
    if not re.fullmatch(rb"syc\{[a-z0-9_]+\}", secret) or len(secret) > 64:
        ap.error("flag must be lowercase syc{...}, at most 64 ASCII bytes")
    rng = random.Random(args.seed) if args.seed is not None else secrets.SystemRandom()
    n = 65
    message = list(secret) + [rng.randrange(256) for _ in range(n - len(secret))]
    key = [rng.randrange(P) for _ in range(n)]
    c, a = seal(message, key)
    data = {"p": P, "n": n, "length": len(secret), "ciphertext": c, "receipt": a}
    args.out.parent.mkdir(parents=True, exist_ok=True)
    args.out.write_text(json.dumps(data, indent=2) + "\n", encoding="utf-8")
    print("[+] public instance written:", args.out)

if __name__ == "__main__":
    main()

```

main 函数前面这一堆只是提取 flag 文件, 确定的是 $n = 65$, 是一个奇数, 然后知道 $key$ 生成的 $receipt, ciphertext$, 记 $r_i$ 为 $receipt_i$, 则可知 $r_i = (key_i + key_{i + 1}) \bmod p$, 可以通过交错加减 $r_0 - r_1 + r_2 - r_3 + r_4 \cdot + r_{n - 1}$ 来得到 $2key_0$, 之后可以得到 $key$, 已知 $message$, 可以得到 $secret$, 然后输出即可得到 flag.

```py
from Crypto.Util.number import *
import gmpy2
import libnum

p = 257
n = 65
receipt = [244, 15, 130, 157, 168, 211, 129, 118, 20, 115, 203, 108, 138, 40, 62, 218, 198, 65, 208, 224, 8, 146, 201, 64, 59, 103, 122, 228, 253, 46, 86, 233, 43, 27, 188, 21, 196, 201, 28, 198, 72, 122, 134, 108, 219, 173, 0, 54, 229, 43, 78, 159, 120, 26, 142, 240, 233, 254, 85, 32, 195, 243, 255, 131, 136]
ciphertext = [216, 7, 228, 124, 10, 112, 42, 25, 45, 194, 136, 23, 46, 45, 189, 80, 100, 67, 214, 190, 245, 240, 111, 29, 237, 30, 38, 73, 164, 75, 31, 38, 242, 81, 110, 232, 123, 177, 221, 218, 45, 195, 179, 72, 80, 213, 81, 170, 198, 45, 3, 197, 130, 126, 45, 19, 37, 231, 162, 170, 220, 41, 52, 79, 1]
k_0_2 = 0
for i in range(n):
    k_0_2 = (k_0_2 + receipt[i] if i % 2 == 0 else k_0_2 - receipt[i])
    k_0_2 %= p
assert(k_0_2 % 2 == 0)
k = []
k.append(k_0_2 // 2)
for i in range(n - 1):
    k.append(((receipt[i] - k[i] + p)) % p)
assert(k[i] >= 0 and k[i] < p for i in range(n))
secret = [chr((m - k + p) % p) for m, k in zip(ciphertext, k)]
print("".join(secret))

# syc{odd_rings_close_the_key}
```

## Admit

题目代码:

```py
#!/usr/bin/env python3
import argparse
import json
from pathlib import Path
import re
import secrets
import threading
import time
from pwn import context
from pwnlib.tubes.server import server

context.log_level = "error"

P = (1 << 61) - 1
DIM = 8
QUERY_LIMIT = 10


def valid_ticket(v):
    return (type(v) is list and len(v) == DIM
            and all(type(x) is int and 1 <= x < P for x in v)
            and sum(v) % P == 1)


def tag(v, coefficients, offset):
    return (offset + sum(x * s for x, s in zip(v, coefficients))
            + sum(v) ** 2) % P


MAX_LINE = 512
MAX_CONNECTIONS = 64
IDLE_TIMEOUT = 10.0
SESSION_TIMEOUT = 60.0


def no_duplicates(pairs):
    obj = {}
    for key, value in pairs:
        if key in obj:
            raise ValueError("duplicate JSON key")
        obj[key] = value
    return obj


class TicketHandler:
    def __init__(self, tube, secret, *, idle_timeout, session_timeout):
        self.tube = tube
        self.secret = secret
        self.idle_timeout = idle_timeout
        self.session_timeout = session_timeout

    def send(self, obj):
        remaining = self.deadline - time.monotonic()
        if remaining <= 0:
            raise TimeoutError
        self.tube.settimeout(min(self.idle_timeout, remaining))
        self.tube.sendline(json.dumps(obj, separators=(",", ":")).encode())

    def read(self):
        # recv(1) keeps buffering bounded; recompute the absolute deadline even
        # when a client continuously trickles bytes.
        line = bytearray()
        while len(line) <= MAX_LINE:
            remaining = self.deadline - time.monotonic()
            if remaining <= 0:
                raise TimeoutError
            self.tube.settimeout(min(self.idle_timeout, remaining))
            b = self.tube.recv(1)
            if not b:
                raise TimeoutError
            if b == b"\n":
                if not line:
                    raise ValueError("empty line")
                return json.loads(line.decode("utf-8"), object_pairs_hook=no_duplicates)
            line.extend(b)
        raise ValueError("oversized line")

    def handle(self):
        self.deadline = time.monotonic() + self.session_timeout
        try:
            coefficients = [secrets.randbelow(P) for _ in range(DIM)]
            offset = secrets.randbelow(P)
            # Sampling without rejection: the last coordinate cannot be zero.
            target = [secrets.randbelow(P - 1) + 1 for _ in range(DIM - 2)]
            excluded = (1 - sum(target)) % P
            x = secrets.randbelow(P - 1 - int(excluded != 0)) + 1
            if excluded != 0 and x >= excluded:
                x += 1
            target.append(x)
            target.append((1 - sum(target)) % P)
            self.send({"version": 1, "p": P, "dimension": DIM,
                       "target": target, "query_limit": QUERY_LIMIT})
            queries = 0
            # At most ten sign requests and one final verification per connection.
            for _ in range(QUERY_LIMIT + 1):
                obj = self.read()
                if type(obj) is not dict:
                    raise ValueError("object required")
                if obj.get("op") == "sign" and set(obj) == {"op", "ticket"}:
                    queries += 1
                    v = obj["ticket"]
                    if queries > QUERY_LIMIT or not valid_ticket(v) or v == target:
                        raise ValueError("invalid sign request")
                    self.send({"tag": tag(v, coefficients, offset)})
                elif obj.get("op") == "claim" and set(obj) == {"op", "tag"}:
                    value = obj["tag"]
                    if type(value) is not int or not 0 <= value < P:
                        raise ValueError("invalid tag")
                    if value == tag(target, coefficients, offset):
                        self.send({"flag": self.secret})
                    else:
                        self.send({"error": "verification failed"})
                    return
                else:
                    raise ValueError("invalid operation")
            self.send({"error": "request limit"})
        except TimeoutError:
            try:
                self.send({"error": "timeout"})
            except (OSError, EOFError, TimeoutError):
                pass
        except (ValueError, UnicodeError, RecursionError):
            try:
                self.send({"error": "invalid request"})
            except (OSError, EOFError, TimeoutError):
                pass
        except (OSError, EOFError):
            pass


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--host", default="0.0.0.0")
    ap.add_argument("--port", type=int, default=31337)
    ap.add_argument("--flag-file", type=Path, default=Path(__file__).resolve().with_name("flag.txt"))
    ap.add_argument("--idle-timeout", type=float, default=IDLE_TIMEOUT)
    ap.add_argument("--session-timeout", type=float, default=SESSION_TIMEOUT)
    ap.add_argument("--max-connections", type=int, default=MAX_CONNECTIONS)
    args = ap.parse_args()
    secret = args.flag_file.read_text(encoding="ascii").rstrip("\r\n")
    if not re.fullmatch(r"syc\{[a-z0-9_]{1,120}\}", secret):
        ap.error("invalid deployment flag")
    if not (0 < args.idle_timeout <= 10 and 0 < args.session_timeout <= 60
            and 1 <= args.max_connections <= 64):
        ap.error("invalid resource limits")
    slots = threading.BoundedSemaphore(args.max_connections)

    def dispatch(tube):
        # Run in the accept thread, before starting a per-client worker.
        if not slots.acquire(blocking=False):
            tube.close()
            return

        def worker():
            try:
                TicketHandler(tube, secret, idle_timeout=args.idle_timeout,
                              session_timeout=args.session_timeout).handle()
            finally:
                tube.close()
                slots.release()

        try:
            context.Thread(target=worker, daemon=True).start()
        except BaseException:
            tube.close()
            slots.release()
            raise

    listener = server(args.port, bindaddr=args.host, fam="ipv4",
                      callback=dispatch, blocking=True)
    print(f"[+] listening on {args.host}:{listener.lport}", flush=True)
    try:
        threading.Event().wait()
    except KeyboardInterrupt:
        pass


if __name__ == "__main__":
    main()

```

整个代码中，我们知道 $tag = (offset + \sum v \cdot coefficient + (\sum v)^2 \bmod{p}$, $\sum v \equiv 1 \pmod{p}$, 由 $\sum v \equiv 1 \pmod{p}$ 我们便可知前面的 $tag$ 公式可以转化为 $offset + \sum v \cdot coefficient + 1 \pmod{p}$, 其中 $offset$ 和 $coefficient$ 里面的 $8$ 个量我们都不知道, 而我们可以询问 $10$ 次, 每次自己构造 $v$, 这样可以利用高斯消元来得到 $offset, coefficient$, 最后用 $target$ 计算出 $tag$ 传回即可.

```py
from Crypto.Util.number import *
import gmpy2
import libnum
from pwn import *
import json
import random

HOST = 'nc1.ctfplus.cn'
POST = 27664

io = remote(HOST, POST)
hello = json.loads(io.recvline())
p = hello["p"]
target = hello["target"]
print("p =", p)
print("target =", target)

def make_ticket(rng):
    while True:
        v = [rng.randrange(1, p) for _ in range(7)]
        last = (1 - sum(v)) % p
        if last != 0:
            v.append(last)
            return v

points = []
tags = []
rng = random.Random(int(12345))
while len(points) < 10:
    v = make_ticket(rng)
    if v == target:
        continue
    io.sendline(json.dumps({"op": "sign", "ticket": v}, separators=(",", ":"), default=int).encode())
    resp = json.loads(io.recvline())
    points.append(v)
    tags.append(resp["tag"])

F = GF(p)
rows = [[F(1)] + [F(x) for x in v] for v in points]
A = Matrix(F, rows)
y = vector(F, tags)
sol = A.solve_right(y)
if sol:
    offsent = int(sol[0])
    cofficient = []
    for i in range(1, 9):
        cofficient.append(int(sol[i]))
    print(offsent)
    print(cofficient)
    print("ok")
ans = offsent
for t, s in zip(target, cofficient):
    ans = (ans + t * s) % p
ans = int(ans)
io.sendline(json.dumps({"op": "claim", "tag": ans}, separators=(",", ":"), default=int).encode())
print(io.recvline().decode())
io.close()
print("end")

# syc{balance_is_not_authentication}
```

## rand_music0

题目源码:

```py
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
encrypt.py —— 题目用的加密脚本

用法:  python3 encrypt.py

行为:
    flag.mp3   --(crypt)-->  flag.enc
    known.txt  --(crypt)-->  known.enc

算法:
    文件按 32 字节一帧；每帧 32 字节密钥流来自一个线性同余发生器
        s <- (A * s + C) mod M        （每产生一个 32-bit 字递推一次）
    一帧消耗 8 个连续输出（8 * 4 = 32 字节），帧内字节再按 PERM 置换:
        ks[frame*32 + i] = frame_bytes[PERM[i]]

    加解密是同一个操作（逐字节 XOR）。
"""
from secret import M, A, C, seed

FRAME_BYTES = 32
FRAME_WORDS = FRAME_BYTES // 4          # = 8

# 帧内字节置换
PERM = [23, 18, 30, 31, 5, 24, 10, 12,
        20, 11, 9, 26, 6, 22, 3, 13,
        28, 14, 1, 8, 29, 25, 27, 19,
        15, 7, 21, 2, 0, 16, 17, 4]


def keystream(nbytes):
    out = bytearray()
    s = seed
    while len(out) < nbytes:
        frame = bytearray()
        for _ in range(FRAME_WORDS):
            s = (A * s + C) % M # LCG
            frame += s.to_bytes(4, "big")
        out += bytes(frame[PERM[i]] for i in range(FRAME_BYTES))
    return bytes(out[:nbytes])


def crypt(data):
    return bytes(a ^ b for a, b in zip(data, keystream(len(data))))


def main():
    flag = open("flag.mp3", "rb").read()
    known = open("known.txt", "rb").read()

    open("flag.enc", "wb").write(crypt(flag))
    open("known.enc", "wb").write(crypt(known))

    print(f"[+] flag.mp3  {len(flag)} B -> flag.enc")
    print(f"[+] known.txt {len(known)} B -> known.enc")


if __name__ == "__main__":
    main()

```

这个题挺有意思, 题目给出了这个代码、known.enc、flag.enc、known.txt, 通过 known.txt 我们可以得到 LCG 的元素, 按照偏移位还原回去后可以求出 LCG 的各个参数, 随后生成一个更长的 LCG 序列, 偏移处理后再与 flag.enc 进行异或, 最后会得到一个 MP3 音频, 播放 MP3, 其中的内容就是 flag 的内容 "我是奶龙！我才是奶龙！我会喷火你会吗?", 去掉标点, 得到 flag.

第一次碰到转化为 MP3 的题目, 后面也遇到了转化为 docx 类型的题目, 这道题还是挺有启蒙作用的(.

```py
from Crypto.Util.number import *
import gmpy2
import libnum

PERM = [23, 18, 30, 31, 5, 24, 10, 12,
        20, 11, 9, 26, 6, 22, 3, 13,
        28, 14, 1, 8, 29, 25, 27, 19,
        15, 7, 21, 2, 0, 16, 17, 4]

known = open("known.txt", "rb").read()
knownenc = open("known.enc", "rb").read()
K = bytes(a ^^ b for a, b in zip(known, knownenc))
flagenc = open("flag.enc", "rb").read()
K = [k for k in K]
raw = bytearray(len(K))
for base in range(0, len(K), 32):
    for i in range(32):
        raw[base + PERM[i]] = K[base + i]
LCG = [
    int.from_bytes(raw[i:i + 4], "big")
    for i in range(0, len(raw), 4)
]

t_LCG = []
for i in range(1, len(LCG)):
    t_LCG.append(LCG[i] - LCG[i - 1])

M = gcd(t_LCG[3] * t_LCG[1] - t_LCG[2] * t_LCG[2], t_LCG[4] * t_LCG[2] - t_LCG[3] * t_LCG[3])
A = t_LCG[1] * gmpy2.invert(t_LCG[0], M) % M
C = (LCG[2] - A * LCG[1] + M) % M
seed = ((LCG[0] - C + M) % M * gmpy2.invert(A, M)) % M
new = []
new.append((seed * A + C) % M)
for i in range(((len(flagenc) + 31) // 32) * 8 - 1):
    new.append((new[i] * A + C) % M)
ks = bytearray()
for base in range(0, len(new), 8):
    frame = b"".join(int(s).to_bytes(4, "big") for s in new[base:base + 8])
    ks.extend(frame[i] for i in PERM)
flag = bytes(a ^^ b for a, b in zip(ks, flagenc))
with open("flag.mp3", "wb") as f:
    f.write(bytes(flag))

# sym{我是奶龙我才是奶龙我会喷火你会吗}

```
