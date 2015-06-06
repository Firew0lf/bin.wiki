How to get the arguments given to a program:
----------------------------------------
```args = {...}```

Like a normal Lua table, the first argument given is in `[1]`, and `[0]` is the name of the program, but may be `nil`. Every entries are strings.

How to return properly:
--------------
```return <number:status>, [...]```

`status` must be 0 in case of success, and 1~255 in other cases.
`...` are strings given as arguments for the next programs.