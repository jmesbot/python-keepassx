# Python KeepassX

[KeePassX](https://www.keepassx.org/) is a cross platform password manager.
However, KeePassX is a desktop GUI application.  That's where
`python-keepassx` comes in.  By using `python-keepassx`, you can access your
passwords using a command line interface to KeePassX.  You can also use the
python library directly in your own python applications.

Python-keepassx: **simple**, command line interface to your passwords.

```
$ kp -d password.kdb list
Password:

+---------+----------------------------------+-----------+
| Title   |               Uuid               | GroupName |
+---------+----------------------------------+-----------+
| mytitle | c4d301502050cd695e353b16094be4a7 | Internet  |
+---------+----------------------------------+-----------+


$ kp -d demo.kdb get Github
Password:

title:     Github
username:  githubuser
url:       github.com/githubuser
notes:


Password has been copied to clipboard.
```

## Aren't there similar projects already?

Yes.  This project is different because it has:

* A simple, straightforward API.
* Full support for key files.
* Both a command line interface and a python API.
* Support for python 3.14 (and higher).

## Development

`python-keepassx` uses [uv](https://docs.astral.sh/uv/) for development:

```
$ uv sync
$ uv run pytest
$ uv run ruff check .
```

## Documentation

Check out the [docs](https://github.com/jamesls/python-keepassx/tree/master/docs) and the
[getting started guide](https://github.com/jamesls/python-keepassx/blob/master/docs/gettingstarted.rst) for more info.  To build
them locally:

```
$ uv run --group docs sphinx-build -b html docs docs/_build/html
```

Check out the [changelog](https://github.com/jamesls/python-keepassx/blob/master/docs/index.rst#changelog) to see what's in the
latest release.
