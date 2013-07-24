The SSR supports several head trackers.

### Razor AHRS

_TODO_

### Polhemus Fastrak

_TODO_

### InterSense ...

_TODO_

### VRPN

Create a config file `vrpn.cfg` with one of the following lines (or similar):

```shell
vrpn_Tracker_Fastrak MyFastrak /dev/ttyUSB0 115200
vrpn_Tracker_Fastrak MyOtherFastrak COM1 115200
vrpn_Tracker_Liberty MyPatriot /dev/ttyUSB1 115200
```

... and start `vrpn_server`. You can choose the name of the Tracker arbitrarily. Then, start the SSR with the given Tracker name, e.g.:

```shell
ssr-binaural --tracker=vrpn --tracker-port=MyFastrak@localhost
```

If the tracker runs on a different computer, use its hostname (or IP address) instead of `localhost`.
You can of course select your head tracker settings by means of [[Configuration Files]].