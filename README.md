# Dictator APT repository

[Dictator](https://github.com/golovinengineer/canopen-dictator), the CANopen
object dictionary editor, for Ubuntu 22.04, Debian 12 and newer, on `amd64`
and `arm64`:

```sh
sudo wget -qO /etc/apt/keyrings/dictator.asc https://golovinengineer.github.io/apt/dictator.asc
sudo tee /etc/apt/sources.list.d/dictator.sources > /dev/null <<'END'
Types: deb
URIs: https://golovinengineer.github.io/apt
Suites: stable
Components: main
Signed-By: /etc/apt/keyrings/dictator.asc
END
sudo apt update && sudo apt install dictator
```

`apt upgrade` then picks up new releases. The key's fingerprint is
`C31B F9F7 CB23 6561 C234 276B 59F1 39A3 4645 1B8D`.

The release workflow of Dictator writes `pool/` and `dists/` and keeps the
last three versions; it replaces this branch with a single commit each time.
