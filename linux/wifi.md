### start wifi

```bash
iwctl station list
```

### connect to saved network

```bash
iwctl station wlan0 scan
iwctl station wlan0 connect "Videotron"
iwctl station wlan0 show
```

### connect to new network

```bash
iwctl
station wlan0 scan
station wlan0 connect "Bell"
```
