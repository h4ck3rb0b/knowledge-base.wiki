https://gtfobins.github.io/
> GTFOBins is a curated list of Unix binaries that can be exploited by an attacker to bypass local security restrictions.

> The project collects legitimate functions of Unix binaries that can be abused to get the fuck break out restricted shells, escalate or maintain elevated privileges, transfer files, spawn bind and reverse shells, and facilitate the other post-exploitation tasks.

# Format string attacks

When you can control a string to be `printf`, you can try supplying format
strings. You can check out the spec
[here](https://en.wikipedia.org/wiki/Printf_format_string#Format_placeholder_specification).

For example:
- `%x` prints the value in hexadecimal
- `%s` prints the (null-terminated) string value of the pointer (might segfault)
- `%n` writes the number of characters before the format string, as an integer,
  to the pointer specified (this is the only format string that can write
  instead of read)

You can also control where the parameter is to be by using `n$`, e.g. `%3$n` for
the 3rd parameter. In reality this means the 3rd location after the string in
the stack.

# How to see SSH password typed by someone logging in
`ps aux | grep ssh | grep net | awk {' print $2'} | xargs -L1 strace -e write -p`

# one-gadget RCE
Create payload for `execve('/bin/sh', NULL, NULL);`

`gem install one_gadget`

# Java RMI registry
https://github.com/frohoff/ysoserial
