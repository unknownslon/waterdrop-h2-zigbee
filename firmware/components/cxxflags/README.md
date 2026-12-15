# cxxflags

Build helper for native ESP-IDF. ESPHome does not pass a per-file `-I` into that toolchain, so each `.cpp` in the protocol components includes a local `cxxflags.inc` copied from this folder.

`__init__.py` registers the include path. Do not put protocol logic here. The parent index is [components/README.md](../README.md).
