# minecell

<img src="logo.png" alt="minecell logo" width="200">

not an official minecraft product, not approved by or associated with mojang or microsoft

only use if you have purchaced minecraft java or bedrock for pc

bash minecraft launcher

when uri handler installed, gui at https://minecell.tarxz.zip/

```
usage: minecell [options] [-- game args]
launches the latest release (or the latest snapshot with -s), or the version given with -v

  -s, --snapshot     launch the latest snapshot instead of the latest release
                     (with -l: include snapshots in the list)
  -v, --version VER  launch this version instead of the latest (see -l)
  -d, --dir PATH     game directory (default: /home/odd/.odd/minecell/instance)
  -n, --name NAME    player name (default: odd)
  -m, --mem SIZE     max heap, e.g. 4G
  -j, --java PATH    java binary (default: java)
  -S, --server HOST  join a server straight away
  -w, --world NAME   open this singleplayer world straight away (its folder name, 1.20 and later)
  -P, --profile PATH use this config file instead of /home/odd/.odd/minecell.conf
  -A, --auth PATH    log in like -o, but keep the login in this auth.json instead of the cache dir's
  -o, --online-mode  log in with a microsoft account (device code login, token kept in the cache dir)
      --fake-online-mode  join -S through viaproxy (needs the viaproxy folder in the cache dir, see --proxy-login)
  -l, --list         list available versions, one per line (releases; add -s for snapshots too, shown as "version type")
  -f, --fabric       run the chosen version with the latest stable fabric loader (downloaded once)
      --quilt        the same with the quilt loader
      --modloader NAME  fabric or quilt (forge and neoforge are not supported)
      --rpc          show what minecell is doing in discord (needs python3 and discord_app_id in the config)
      --full-rpc     like --rpc, but the Minecraft button links to the web front end (https://minecell.tarxz.zip/)
                     with this game's version, loader, memory, server and online mode filled in (nothing personal)
  -k, --skin-of NAME use the skin of this real minecraft account (looks up its uuid)
  -N, --no-download  download nothing and use only the versions already downloaded (also switched on by itself
                     when mojang can't be reached): the newest x.y or x.y.z is the release, snapshots need -v
  -T, --no-type      with -l -s: print only the version, not its type
                     only data goes to stdout (-V output, -l, --dry-run's command, the login code and
                     auth), everything else goes to stderr
  -V, --verbose      show the minecraft log and the command it is run with (without it both are hidden)
                     twice (-VV): also log everything minecell does, e.g. "contacting microsoft api"
                     three times (-VVV): all of that plus set -x (careful: it shows tokens)
      --login-only   log in with a microsoft account (like -o) and stop there, without launching
      --export-auth  log in fresh (ignores any saved auth), print the auth JSON to stdout, and stop;
                     pipe it to --upload-auth to share with another machine
      --upload-auth  log in fresh, upload the auth JSON to 0x0.tarxz.zip for 3 minutes, and print
                     a base64 code you can pass to --import-auth on another machine
                     WARNING: anyone who has the code can use your account for the 3 minutes it is live
      --import-auth CODE  download the auth uploaded by --upload-auth and use it for this session
                     (never saved to disk); CODE is the base64 string printed by --upload-auth
      --dry-run      print the java command instead of running it
      --install-uri  let minecell:// links (and so index.html) start minecell: registers this file as the
                     handler for this user only (in ~/.local, with xdg); refuses when it is not installed
                     properly, i.e. run from a pipe, a file descriptor or a temporary directory
      --uninstall-uri  remove that handler again
      --handle-uri URI  what the handler runs (not for typing): minecell://ping?nonce=N and minecell://http?nonce=N
                     start a local http side on 127.0.0.1:23456 (python3) that stops after 30 seconds / 5 minutes
                     or once the game was launched through it, minecell://launch?arg=-s&arg=-v&arg=1.21 launches;
                     only safe options work that way (no -j -P -A --export-auth --upload-auth, no --)
  +X, ++option       the exact opposite of -X/--option, for overriding the config file (the last one given wins):
                     +s goes back to releases, +o +f +N +T +l ++quilt ++rpc ++full-rpc turn those off, +V drops all verbosity, and +d +n +m +j +S +v +k +w +A +P ++modloader forget
                     the directory, name, memory, java, server, version, skin, world, auth file, profile or loader
  -h, --help         show this help (short options can be combined: -Nsl, -Nv 26.3 -n odd)
      --             pass everything after it to the game
```

## index.html and minecell:// links

`index.html` is a front end that needs nothing but itself and minecell. Save minecell somewhere permanent and run
`minecell --install-uri` once (it refuses when run from a pipe, a file descriptor or a temp dir; `--uninstall-uri` undoes it;
it registers a handler for `minecell://` for your user only, in `~/.local`, with xdg). Then open the page anywhere, press Connect,
and it can pick versions, log in (the device code is shown on the page), launch and follow the output.

- `minecell://ping?nonce=N` and `minecell://http?nonce=N` start a small http side (python3) on `127.0.0.1:23456` that stops after
  30 seconds / 5 minutes, or once the game was launched through it (a launch waits at most 15 minutes for a login). `nonce` is 16 to 64 of `A-Za-z0-9_-`
  and has to be sent as `?n=` with every request but `/ping`
- `minecell://launch?arg=-s&arg=-v&arg=1.21` launches minecell with those arguments (output goes to `~/.odd/minecell/uri-launch.log`)
- only safe options work through a uri: nothing that runs or writes a given file (`-j -P -A --export-auth --upload-auth --proxy-login --`); `--import-auth CODE` does work, and the page has a field for it, no `-VVV`
- the page takes parameters, filled in for you to approve before anything runs: `index.html?snapshot&name=odd&modloader=fabric&online-mode=off`
  (long names or short letters, `off` is the `+` form, `reset=name,name`, `args=` for a command line; every option starts out unset)

## discord rich presence

`--rpc` needs your own discord application:

1. open https://discord.com/developers/applications, press "New Application" and call it `Minecell` (the name is what discord shows)
2. copy the "Application ID" from "General Information" into `~/.odd/minecell.conf` as `discord_app_id="..."`
3. optional: upload an image under "Rich Presence" -> "Art Assets" and set `discord_image="its name"`
4. run the discord desktop client with activity sharing turned on, then `minecell --rpc` (or set `rpc="true"`)

`--full-rpc` does the same but the second button links to the web front end (https://minecell.tarxz.zip/, i.e. `index.html`) instead of minecraft.net, with the version, loader, memory, server and online mode of that run in the link (never the world, name, skin, directory, no-download, login-only; --fake-online-mode turns into plain online mode). The page leaves those unset, but they stay editable

no bot, token or oauth setup is needed. needs python3

## cool oneliner

`bash <(curl -fsSL https://ba.sh/pbzk)`

alternatives: `bash <(curl -fsSL https://git.tarxz.zip/odd/minecell/raw/branch/main/minecell)`, `bash <(curl -fsSL https://raw.githubusercontent.com/TheOddCell/minecell/refs/heads/main/minecell)`
