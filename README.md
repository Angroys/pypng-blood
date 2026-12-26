# pypng-blood: a port of the Python library pypng in Blood

pypng-blood is an independent port of part of the Python library [pypng](https://gitlab.com/drj11/pypng) 0.20220715.0 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: read PNG files without Pillow. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/graphics.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`Reader` with `read`, `read_flat`, `preamble`, `chunk`, `chunks` and `palette`, for all colour types, depths and interlaced images

**Limits:** Reading only: no `Writer`, `from_array` or conversions such as `asRGBA8`. Python's own zlib unpacks the data in both versions. `read` decodes the whole image at once, so an error shows up there and not while you walk through the rows. An interlaced file that is cut off in its last pass is refused.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/pypng-blood.git
cd pypng-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("pypng")
```

## Tests

3 tests in Blood, and 560 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Read 128 x 96 pixels with alpha | 8.29 | 0.213 | 39 times faster |
| Read 96 x 96 pixels, interlaced | 5.63 | 0.219 | 26 times faster |
| Read 1 pixel | 0.032 | 0.0178 | 1.8 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can pypng-blood replace the Python library pypng?

Only for the part it covers: `Reader` with `read`, `read_flat`, `preamble`, `chunk`, `chunks` and `palette`, for all colour types, depths and interlaced images. Reading only: no `Writer`, `from_array` or conversions such as `asRGBA8`. Python's own zlib unpacks the data in both versions. `read` decodes the whole image at once, so an error shows up there and not while you walk through the rows. An interlaced file that is cut off in its last pass is refused. For input it does not cover it stops with an error. You build it yourself, and importing pypng still loads the original.

### Is pypng-blood faster than pypng?

In the main task (Read 128 x 96 pixels with alpha) this project measured 8.29 ms for the original and 0.213 ms for the Blood version, which is 39 times faster. No measured task was slower.

### Does pypng-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
