# Tabs
Tabs ***must not*** be used.

Instead, indentation is of **2** spaces.

# Functions

## Python

```python
def foo(arg1, arg2, arg3=arg3, ...):
  '''
  Foo function!
  '''
  # some code
  return 'Hello, world!'
```

## C

```c
/* Foo function! */
const char *foo(void arg1, void arg2, void *arg3, ...) {
  /* some code */
  return "Hello, world!";
}
```

## Bash

```bash
# Foo function!
function foo {
  # some code
  if [[ 1 -eq 1 ]]; then
    # do something
  fi
  return "Hello, world!"
}
```