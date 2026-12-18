# cojoz examples

Worked examples for cojoz: each one shows a small input with a crc report problem and the exact report it produces.

## Example 1

```
$ cojoz sample1.txt
cojoz: digest 1: ok (crc report)
```

Exit status: 0.

## Example 2

```
$ cojoz sample2.txt
cojoz: digest 2: ok (crc report)
```

Exit status: 0.

## Example 3

```
$ cojoz sample3.txt
cojoz: digest 3: fix (crc report)
```

Exit status: 1.

