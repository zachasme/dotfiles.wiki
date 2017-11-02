Download unreal goty from gog.com

```
### DEPS

pacman -Syu lib32-sdl lib32-libgl

### EXTRACT INNO
# silent
# extract
# convert lowercase
# progess bar
# to directory
# TODO: convert to lowercase?
innoextract -se -p1 -d ./extract ./setup_ut_goty_2.0.0.5.exe
# extract some extra linux files, found at: https://wiki.dotslashplay.it/en/games/unreal-tournament
tar -x -f ut99v451-linux.tar.gz  -C ./extract/app/

./run.sh

```

run.sh contains:
```
#!/bin/sh -e

# Setting game-specific variables
GAME_ID="unreal"
GAME_EXE="System/ut-bin"
GAME_PATH="./extract/app/"

# Setting extra variables
GAME_EXE_PATH="${GAME_PATH}/${GAME_EXE}"

# Launching the game
cd "${GAME_EXE_PATH%/*}"
mkdir -p "${HOME}/.loki/ut/System"
./"${GAME_EXE_PATH##*/}" \$@

exit 0
```