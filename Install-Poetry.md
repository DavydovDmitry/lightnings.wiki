1. Change `python` on `python3` to use it as a default:
```shell script
curl -sSL https://raw.githubusercontent.com/python-poetry/poetry/master/get-poetry.py | python3
```

2. If on run `poetry` you see `Command 'poetry' not found...`

add to the end of `~/.profile`
```shell script
export PATH="$HOME/.poetry/bin:$PATH"
```