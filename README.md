# base58-blood: a port of the Python library base58 in Blood

base58-blood is an independent port of part of the Python library [base58](https://github.com/keis/base58) 2.2.0 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: Base58 text, as in Bitcoin addresses. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/encoding.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`b58encode` and `b58decode` with the Bitcoin alphabet

**Limits:** No other alphabets, no checksum functions and no `autofix`.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/base58-blood.git
cd base58-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("base58")
```

## Tests

3 tests in Blood, and 317 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Encode 500 keys of 32 bytes | 3.81 | 1.07 | 3.6 times faster |
| Decode 500 keys of 32 bytes | 2.57 | 1.28 | 2.0 times faster |
| Encode 4 KB at once | 12.4 | 3.22 | 3.8 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can base58-blood replace the Python library base58?

Only for the part it covers: `b58encode` and `b58decode` with the Bitcoin alphabet. No other alphabets, no checksum functions and no `autofix`. For input it does not cover it stops with an error. You build it yourself, and importing base58 still loads the original.

### Is base58-blood faster than base58?

In the main task (Encode 500 keys of 32 bytes) this project measured 3.81 ms for the original and 1.07 ms for the Blood version, which is 3.6 times faster. No measured task was slower.

### Does base58-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
