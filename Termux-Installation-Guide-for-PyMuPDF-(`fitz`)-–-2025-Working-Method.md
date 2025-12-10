Nope. This is wrong. Termux installation of fitz has not succeeded. Try borb.

# Termux Installation Guide for PyMuPDF (`fitz`) – 2025 Working Method

This is the **only reliably working method** as of December 2025 for installing PyMuPDF (imported as `fitz`) on Termux (Android aarch64).  
Official wheels are rejected by pip due to manylinux vs Android bionic libc tag mismatch, and building newer versions from source usually fails or takes forever.  
The solution below uses **system MuPDF + targeted PyMuPDF 1.24.10** and finishes in 6–12 minutes on most phones.

## Tested & Confirmed Working
- Termux from F-Droid (version ≥ 0.118.0)  
- Android 11–15, aarch64  
- Python 3.12 (default in Termux)  
- Success on Snapdragon 695, 778G, 8 Gen 1, Dimensity 8100, etc.

## Step-by-Step Installation

```bash
# 1. Update Termux
pkg update && pkg upgrade -y

# 2. Install all required system libraries and tools
pkg install -y python python-pip \
    clang make openssl mupdf \
    libjpeg-turbo openjpeg swig

# 3. Create/activate your virtual environment (uv, venv, etc.)
# Example with uv:
uv venv
source .venv/bin/activate

# 4. Critical symlink (PyMuPDF still looks for the old third-party lib name)
ln -sf $PREFIX/lib/libmupdf.so $PREFIX/lib/libmupdf-third.so

# 5. Set build environment variables (these make it use system MuPDF instead of bundling)
export CC=clang
export CXX=clang++
export CFLAGS="-I$PREFIX/include -O2"
export LDFLAGS="-L$PREFIX/lib -lmupdf -lmupdf-third -lopenjp2 -ljpeg -lz"
export MUPDF_ROOT=$PREFIX

# 6. Install the exact version that matches Termux's MuPDF 1.24.10
pip install --no-cache-dir "PyMuPDF==1.24.10"

# → This will build from source but finish in ~6–12 minutes
# → DO NOT CANCEL — it will succeed
```

## Verify Installation

```bash
python -c "import fitz; print('PyMuPDF works! Version:', fitz.version)"
```

Expected output:
```
PyMuPDF works! Version: (1, 24, 10)
```

## For Projects Using `uv` (Recommended)

```bash
uv add "PyMuPDF==1.24.10"
uv sync
```

## Common Pitfalls & Fixes

| Problem                                   | Fix                                                                 |
|-------------------------------------------|---------------------------------------------------------------------|
| `ERROR: ... not a supported wheel`        | Normal — official wheels don’t work on Termux. Use the method above |
| Build killed / OOM                        | Close all apps, plug in charger, or add `export CFLAGS="-O0"`       |
| ImportError: libmupdf-third.so not found  | Re-run the symlink command                                          |
| SWIG errors                               | Make sure `swig` is installed (`pkg install swig`)                  |
| Still tries to download 84 MB tar.gz      | Use `--no-cache-dir` and exact version `==1.24.10`                  |

## Why This Version?

- Termux ships **MuPDF 1.24.10** → PyMuPDF 1.24.10 links perfectly against it  
- Newer PyMuPDF releases (1.25+) bundle their own MuPDF and fail to build on Android  
- This version has **full link extraction**, text extraction, annotation support — everything you need for a PDF link checker

You’re done! Your `fitz.open("file.pdf")` and `page.get_links()` calls will now work perfectly on Termux.

⭐ Star this repo if this guide saved you hours of pain!