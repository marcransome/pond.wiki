
⚠️ **Work in progress**

# The road to 1.0.0

`pond` started life as a small project intended to make working with a large number of [fish shell](https://fishshell.com) environment variables a little easier, or at least more manageable than adding everything to `~/fish/config.fish`.

Its primary goals were two-fold:

* To group common configuration into named collections (hence the term _ponds_)
* To have the ability to control _when_ those configurations are applied to the shell environment

## The original design

The original design (<=`1.0.0`) revolved around a flat file hierarchy rooted in `$__fish_config_dir/pond`.

This directory itself contained two primary subdirectories:

```
.
└── $__fish_config_dir/
    └── pond/
        ├── regular/
        └── private/
```

The terms `regular` and `private` were intended to distinguish those files that may contain sensitive content such as API keys. They were also intended for use in future commands such as `export`.

Additional subdirectories were created, one for each pond, under either the `regular` or `private` directory. An additional `links` directory was created at the same level as `regular` and `private`, which completes the basic directory hierarchy:

```
.
└── $__fish_config_dir/
    └── pond/
        ├── links/
        │   └── ..
        ├── regular/
        │   └── ..
        └── private/
            └── ..
```

...