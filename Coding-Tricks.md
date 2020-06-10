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
    text = pytesseract.image_to_string(Image.open(i),config = '--psm 10 --oem 3 -c tessedit_char_whitelist=0123456789' , lang = 'eng')
    obj = {'iname':i,'number':int(text)}
    output.append(obj)



```
