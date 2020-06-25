# Pwntools

Pwntools is a very useful library for CTFs.

## Installation
`pip install pwntools`

## Common functions
`from pwn import *`

- `context.binary = './a'` sets the context of the script to the `./a` binary
- `remote('ip', port)` connect to the remote binary
- `process('./bin')` connect to the local binary

From the connection, can do these things
- `.sendline`
- `.recvline`
- `.recvuntil` to receive until a certain string is seen
- `.interactive` jump to interactive mode, as if you are in `nc`

Pwn specific ones:
- `shellcraft` assembly code library to do things. e.g. `shellcraft.cat`,
  `shellcraft.sh`
- `asm` and `disasm` to assemble and disassemble things
- `p32` to pack 32-bit number to bytes respecting endianness (also `p8`, `p16`, `p64`)
- `u32` to unpack

# Parallelizing Brute Force Search

[source](https://github.com/h4ck3rb0b/m0lecon-2020/blob/master/m0lecon%2B/c.py)
```python
from multiprocessing.pool import Pool

def f(prefix, i):
    """
    prefix: str
    i: int

    new gues: prefix + chr(i)
    returns bool
    """
    return True

with Pool() as p:
    prefix = "ctfflag{"
    while len(prefix) < 250:
        print(f"Prefix = {prefix}")
        for i in p.starmap(f, ((prefix, i) for i in range(32, 127))):
            if i:
                print(f"Char is {i} = {chr(i)}, so far prefix = {prefix}")
                prefix += chr(i)
                break
    print(f"Password = {prefix}")
```

# Reversing a hex dump
```
<flag xxd -p -c1 | tac | xxd -p -r > reverse 
```

# OCRing images in a directory

```python
import os
import pytesseract
from PIL import Image
chunks = os.listdir()
output = []
for i in chunks:
    text = pytesseract.image_to_string(Image.open(i), config = '--psm 10 --oem 3 -c tessedit_char_whitelist=0123456789', lang = 'eng')
    obj = {'iname':i, 'number':int(text)}
    output.append(obj)
```

# Crypto helpers
```python
def array_xor(v, w):
    return [a ^ b for a, b in zip(v, w)]

def int_to_str(n):
    s = ''
    while n > 0:
        s = chr(n % 256) + s
        n //= 256
    return s

def str_to_int(s):
    n = 0
    for c in s:
        n *= 256
        n += ord(c)
    return n
```

# Image and array conversions
```python
from PIL import Image
import numpy as np

def image_to_array(filename):
    with Image.open(filename) as img:
        return (np.array(img), img.mode)

def array_to_image(arr, mode='rgb'):
    return Image.fromarray(arr, mode=mode)
```

# HTTP server that prints request info
```python
from http.server import HTTPServer, SimpleHTTPRequestHandler
class Handler(SimpleHTTPRequestHandler):
    def do_GET(self):
        print(self.client_address)
        print(self.headers)
        super().do_GET()
HTTPServer(("", 8000), Handler).serve_forever()
```