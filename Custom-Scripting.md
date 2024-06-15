# About

This will be about programming with included parser library

# RHAI Scripting

Within `src/modules`, there are some interesting pre-made functionalities that can be scripted with RHAI.

I recommend checking out [source code](https://github.com/khanghugo/gchimp/tree/master/src/modules) to know about the existing functions

Example:

In `my_script.rhai`
```rust
let smd = new_smd("./examples/duplicate.smd");

smd.duplicate_triangle("neon_blue", "yesman");

smd.write("./examples/duplicate_out.smd");
```

In the shell
```sh
$ ./gchimp custom_script my_script.rhai
```

# Using APIs
At the moment, you can manipulate [.map](https://github.com/khanghugo/gchimp/tree/master/map), [.smd](https://github.com/khanghugo/gchimp/tree/master/smd), [.wad](https://github.com/khanghugo/gchimp/tree/master/wad), and [.qc](https://github.com/khanghugo/gchimp/tree/master/qc) formats.

Those are the bases of gchimp. 

You can write your own functionality too!

Feel free to check out 

