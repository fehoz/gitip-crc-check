# gitip-crc-check examples

Worked examples for gitip-crc-check: each one shows a small input with a crc check problem and the exact report it produces.

## Example 1

```
$ gitip-crc-check sample1.txt
gitip-crc-check: digest 1: fix (crc check)
```

Exit status: 1.

## Example 2

```
$ gitip-crc-check sample2.txt
gitip-crc-check: digest 2: ok (crc check)
```

Exit status: 0.

## Example 3

```
$ gitip-crc-check sample3.txt
gitip-crc-check: digest 3: warn (crc check)
```

Exit status: 1.

