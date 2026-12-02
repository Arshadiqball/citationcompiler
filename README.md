# citationcompiler

**Citations have to compile. A marker that does not resolve is a build error.**

Emits an answer file only when every claim marker resolves to a known span. A broken citation is a build error.

Python 3.11 or newer. The standard library is the whole dependency list. No API keys.

## Test

```bash
python test_citationcompiler.py
```

## API

`BuildError`, `build`

## License

MIT
