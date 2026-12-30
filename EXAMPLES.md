# gatev examples

Worked examples for gatev: each one shows a small input with a user guard problem and the exact report it produces.

## Example 1

```
$ gatev sample1.txt
gatev: instruction 1: ok (user guard)
```

Exit status: 0.

## Example 2

```
$ gatev sample2.txt
gatev: instruction 2: fix (user guard)
```

Exit status: 1.

## Example 3

```
$ gatev sample3.txt
gatev: instruction 3: warn (user guard)
```

Exit status: 1.

