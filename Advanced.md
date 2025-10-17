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
makexe.main(folder_path, args)
```
When this flag is specified it will skip the confirmation of moving onto the [second phase](https://github.com/MrBooks36/PyCompyle/blob/main/components/makexe.py).  
Getpass it used go if the user bumps there keyboard it will not show up.

---


### `-f`, `--folder`
When this flag is specified the [compiler](https://github.com/MrBooks36/PyCompyle/blob/main/components/makexe.py) will remove the `.build` suffix from the build folder and point all operations to the new folder.

---

### `-zip`, `--zip`
The [compiler](https://github.com/MrBooks36/PyCompyle/blob/main/components/makexe.py) will compress the folder into a `.zip` file before cleanup.  
Will automatically imply the `--folder` flag.

---

### `-bat`, `--bat`
The [compiler](https://github.com/MrBooks36/PyCompyle/blob/main/components/makexe.py) will create a .bat file with the name of the original script (e.g. test.py) this this code:
``` batch
@echo off
%~dp0\python.exe %~dp0\__main__.py
```  
Will automatically imply the `--folder` flag.

---

### `-i`, `--icon`
The [compiler](https://github.com/MrBooks36/PyCompyle/blob/main/components/makexe.py) will download [ResourceHacker](https://www.angusj.com/resourcehacker) and use it to add the icon to the executable

---

### `-p`, `--package`
When this flag is passed the import wrapping system will append the listed packages to the `temp_script.py` that checks for imports with: 
```python
str([m.__name__ for m in sys.modules.values() if m])
``` 

---

### `-v`, `--verbose`
The program will setup logging with the logging level of `debug`.  
Pretty simple.

---

### `-w`, `--windowed`
The [compiler](https://github.com/MrBooks36/PyCompyle/blob/main/components/makexe.py) will use the pre-made windowed bootloader instead of the normal bootloader

---

### `-k`, `--keepfiles`
The program will skip the cleanup of files.   
Pretty simple.

---

### `-d`, `--debug`
Enables all debugging tools: --verbose --keepfiles --folder and disables --windowed and --zip
```python
if args.debug:
 args.verbose = True
 args.keepfiles = True
 args.folder = True
 args.zip = False
 args.windowed = False
```

---

### `-c`, `--copy`
This will copy items excluding  pycache, .git, .github, .gitignore, readme*, licence*, .vscode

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
