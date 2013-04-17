# Configuration Files

Most options of the SSR can be specified using configuration files.
Configuration files are loaded automatically from several fixed paths in the file system (if available) and from arbitrary paths given with the `--config` command line option.

Configuration files are loaded in the following order, if certain options are specified more than once, the last occurence counts:

1. `/Library/SoundScapeRenderer/ssr.conf`
1. `/etc/ssr.conf`
1. `$HOME/Library/SoundScapeRenderer/ssr.conf`
1. `$HOME/.ssr/ssr.conf`
1. the path(s) specified with the `--config` option(s)

To see all (?) possible options, have a look at the file `data/ssr.conf.example`.