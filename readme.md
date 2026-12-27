## jellyrpc

a simple jellyfin discord rpc daemon written in golang

<p align="center">
  <img src="images/movie.png" width="48%" />
  <img src="images/series.png" width="48%" />  
</p>

```md
features:
  - lightweight
  - easy setup
  - supports Quick Connect
  - cover art fetching
```

> cover art is served by bridge (jellyrpc.rot.sh) if instance not public

## install

### arch (aur)

```bash
yay -S jellyrpc # or paru, etc
```

### other

> requires `git`, `go` and `make`

```bash
git clone https://github.com/snowsucks/jellyrpc

cd jellyrpc

make install
```

> makefile install action only supports systemd systems

## setup

### quick
```bash
jellyrpc setup
```

very basic setup wizard. works with quick connect, user token, or api key

### manual

config file is at `~/.config/jellyrpc/config`, an example config can be found [here](https://github.com/snowsucks/jellyrpc/blob/main/config.example)

bare minimum values:

```ini
JELLYFIN_URL=  # your jellyfin instance
JELLYFIN_KEY=  # api key generated in jellyfin dashboard, see below for user token instead
JELLYFIN_USER= # whos watching status to use
```
use `jellyrpc check` to test the config

then start the daemon: `systemctl --user enable --now jellyrpc`

<details>
  <summary>
<strong>can't use quick connect and have no api key</strong>
  </summary>
<br>
if the jellyfin instance you're using doesn't support Quick Connect and you're unable to get an api key (e.g. friends instance) you can use a user token instead.
<br><br>

you can fetch this manually by looking at a requests `Authorization` header in devtools, and grabbing at the `Token=""` value

alternatively you can use the below js snippet by pressing F12 and pasting it in the console:

```js
(function() {
    const originalFetch = window.fetch;
    window.fetch = async function(...args) {
        const headers = args[1]?.headers || {};
        const token = headers['X-MediaBrowser-Token'] || headers['Authorization'] || headers['X-Emby-Token'];

        if (token) {
            console.log("jellyfin token:", token.includes('Token=') ? token.split('Token="')[1].split('"')[0] : token);
            window.fetch = originalFetch;
        }
        return originalFetch.apply(this, args);
    };
    console.log("click anything and it should output your token");
})();
```

you can then just use this token in `jellyrpc setup` or for the `JELLYFIN_KEY` option in config
</details>

## config options

|option|default|meaning|
|-|:-:|-|
|`JELLYFIN_URL`|  | jellyfin instance to use
|`JELLYFIN_KEY`|  | jellyfin api key or user token
|`JELLYFIN_USER`|  | jellyfin user(name) to set the watching status of
|`POLL_RATE`| 5 | how often the daemon will poll in seconds
|`PAUSE_TIMEOUT`| 10 | number of minutes idle before stopping rpc (0 = disabled)
|`APP_ID`| see [main.go](https://github.com/snowsucks/jellyrpc/blob/main/main.go) | discord app id to use for rpc
|`ARTWORK_SOURCE`| auto | override artwork source for rpc (`jellyfin` or `bridge`)
|`DB_LINK`| false | use rpc title as a link to imdb/tvdb for the episode/movie
|`USE_EPISODE_ART`| false | prefer using per episode cover art (for series)

## usage
```
USAGE
  jellyrpc <subcommand>

SUBCOMMANDS
  run      start the daemon (default)
  setup    run the setup wizard
  check    test the config and jellyfin connection
  version  print jellyrpc build version or hash
  help     show this message
```

## troubleshooting

- run `jellyrpc check` and verify nothing fails
- or check the logs (`journalctl --user -u jellyrpc -n 30`)
- or make an issue and attach log

## manual build

```bash
make build

# or

git clone https://github.com/snowsucks/jellyrpc

cd jellyrpc

go build -ldflags="-s -w"
```

## update

aur: automatic if i remember to bump

manual: `git pull` then `make install` again or rebuild manually

then restart the service `systemctl --user restart jellyrpc`

## future

- [ ] improve setup
  - [ ] secrets input
  - [ ] colour/formatting
- [ ] improve check
  - [ ] more checks
  - [ ] colour/formatting
- [ ] windows support
  - [ ] rpc over ipc
  - [ ] install(er)
  - [ ] service/sched task
- [ ] nix flake option
- [ ] open source the bridge service
