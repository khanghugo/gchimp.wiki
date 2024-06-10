# About

Command-line interface is supported along with graphical interface. This will help integrate gchimp into your workflow easily

# Usage

```sh
khang@fedora:~/gchimp$ ./target/release/gchimp --help
map2prop-rs

Available modules:
custom_script
texture_scale
rotate_prop_static
texture_scale
s2g
missing_texture
```

```sh
khang@fedora:~/gchimp$ ./target/release/gchimp s2g
error: the following required arguments were not provided:
  --path <PATH>

Usage: gchimp s2g --path <PATH>

For more information, try '--help'.
```

Simply running the binary with **AT LEAST ONE** extra argument will print out the CLI help. By then, you can choose a command and it will show you help text.



# Need-to-knows

I don't maintain this part as well as it should be like the graphical part. So some of the times there will be missing features for command-line because I don't have the motivation to add that.