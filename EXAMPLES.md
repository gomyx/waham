# waham examples

Worked examples for waham: each one shows a small input with a leap second scan problem and the exact report it produces.

## Example 1

```
$ waham sample1.txt
waham: timestamp 1: fix (leap second scan)
```

Exit status: 1.

## Example 2

```
$ waham sample2.txt
waham: timestamp 2: warn (leap second scan)
```

Exit status: 1.

## Example 3

```
$ waham sample3.txt
waham: timestamp 3: fix (leap second scan)
```

Exit status: 1.

