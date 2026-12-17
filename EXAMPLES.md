# porej examples

Worked examples for porej: each one shows a small input with a pbkdf report problem and the exact report it produces.

## Example 1

```
$ porej sample1.txt
porej: digest 1: ok (pbkdf report)
```

Exit status: 0.

## Example 2

```
$ porej sample2.txt
porej: digest 2: warn (pbkdf report)
```

Exit status: 1.

## Example 3

```
$ porej sample3.txt
porej: digest 3: ok (pbkdf report)
```

Exit status: 0.

