# PyCompyle Advanced Commands Internal Reference

This is a list of more technical notes on args and functions (Can contain code or features not fully released yet)

---

## General Format
```bash
python -m PyCompyle [options] source_file.py
```

## General Notes
argparse is used for parsing arguments 

## Command List Template

### `-nc`, `--noconfirm`
```python
if not args.noconfirm:
        getpass('Press Enter to continue building the EXE') 
```
Getpass it used go if the user bumps there keyboard it will not show up 

---


### `-f`, `--folder`
Fill this in: How PyCompyle switches from onefile EXE to folder build internally.

---

### `-zip`, `--zip`
Fill this in: How PyCompyle builds a zip package instead of a onefile EXE internally.

---

### `-bat`, `--bat`
Fill this in: How PyCompyle creates and links a .bat file for launching the script.

---

### `-i`, `--icon`
Fill this in: How PyCompyle embeds or replaces the EXE icon internally.

---

### `-p`, `--package`
Fill this in: How PyCompyle resolves and includes additional packages manually.

---

### `-v`, `--verbose`
Fill this in: How PyCompyle enables detailed logging internally.

---

### `-w`, `--windowed`
Fill this in: How PyCompyle configures the EXE to suppress the console internally.

---

### `-k`, `--keepfiles`
Fill this in: How PyCompyle decides which build files to retain internally.

---

### `-d`, `--debug`
Fill this in: How PyCompyle activates debugging tools, affects other options, and processes internally.

---

### `-c`, `--copy`
Fill this in: How PyCompyle copies additional files or folders into the build directory internally.

---

### `-uac`, `--uac`
Fill this in: How PyCompyle adds a UAC prompt to the EXE internally.

---

### `--force-refresh`
Fill this in: How PyCompyle removes cache and reinstalls components internally.

---

### `--disable-compressing`
Fill this in: How PyCompyle bypasses file compression internally.

---

### `--disable-password`
Fill this in: How PyCompyle disables password protection on onefile EXE internally.
