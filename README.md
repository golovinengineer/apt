# APT repository

Packages for `amd64` and `arm64`:

- `scat`: [scat](https://github.com/golovinengineer/scat), a serial terminal
  for embedded developers. Any Debian or Ubuntu version.
- `dictator`: [Dictator](https://github.com/golovinengineer/canopen-dictator),
  the CANopen object dictionary editor. Ubuntu 22.04, Debian 12 and newer.

Add the repository once; it serves both packages:

```sh
sudo wget -qO /etc/apt/keyrings/dictator.asc https://golovinengineer.github.io/apt/dictator.asc
sudo tee /etc/apt/sources.list.d/dictator.sources > /dev/null <<'END'
Types: deb
URIs: https://golovinengineer.github.io/apt
Suites: stable
Components: main
Signed-By: /etc/apt/keyrings/dictator.asc
END
sudo apt update
```

Then install what you need:

```sh
sudo apt install scat
sudo apt install dictator
```

`apt upgrade` then picks up new releases. The key's fingerprint is
`C31B F9F7 CB23 6561 C234 276B 59F1 39A3 4645 1B8D`.

The release workflows of both projects write `pool/` and `dists/` and keep
the last three versions of each package; they replace this branch with a
single commit each time.
