# Use On Phone (Termux)

## Install basics
```sh
pkg update
pkg install python git
```

## Get the project
```sh
git clone https://github.com/bilbywilby/keystone.git
cd keystone
```

## Easy check
```sh
sh scripts/peepaw_meemaw_check.sh
```

## Check a file
```sh
sh scripts/check_my_file.sh Health/fixtures/claim_fixtures_timely_filing.json
```

## Open the easy app
```sh
sh scripts/open_app.sh
```
Then open `http://localhost:8080` in your phone browser.

## Tips
- Keep files private.
- Do not paste SSNs or full medical records into shared chats.
- If a command says "permission denied", run: `chmod +x scripts/*.sh`
