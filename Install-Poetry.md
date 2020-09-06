1. Change `python` on `python3` to use it as default:
```shell script
curl -sSL https://raw.githubusercontent.com/python-poetry/poetry/master/get-poetry.py | python3
```

2. If `Command 'poetry' not found`:

add to the of file `~/.profile`
```shell script
export PATH="$HOME/.poetry/bin:$PATH"
```