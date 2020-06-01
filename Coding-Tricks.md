## Parallelizing Brute Force Search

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