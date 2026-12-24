This directory contains a Python script that generates a Safetensors file.
I use the generated file to unit-test my Rust library.

```sh
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python generate.py
```
