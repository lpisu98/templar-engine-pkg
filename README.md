# templar-engine-pkg

Installable packaging of the [creativcoder/templar](https://github.com/creativcoder/templar)
"dead simple template engine" (plain Python package, not on PyPI).

The engine's modules use absolute imports (`from ifnode import IfNode`, ...), so they are
shipped as top-level modules. `templar.py` is the engine's `__init__.py` (the `Templar` class).

## Install

    pip install git+https://github.com/lpisu98/templar-engine-pkg.git

## Usage

    from templar import Templar
    t = Templar()
    t.compile('Hello {{ name }}! {% for i in items %}{{ i }} {% endfor %}')
    print(t.render({'name': 'World', 'items': ['a', 'b']}))
