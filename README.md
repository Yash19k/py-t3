# Python Practice: File Handling & Modules

Jupyter notebooks from my Python practice sessions. They focus on **file handling** (opening, reading, writing and moving through files) and working with built-in **modules**.

## Notebooks

| Notebook | Topics |
|---|---|
| [`Day-2_01.ipynb`](Day-2_01.ipynb) | Opening files, `w+` mode, reading/writing with `with open(...)`, collecting file data into lists |
| [`File_Access_Mode.ipynb`](File_Access_Mode.ipynb) | File access modes (`r`, `w`, `a`, `+`), `%%writefile`, `read()`, `tell()` and `seek()` for cursor position |
| [`Day-4.ipynb`](Day-4.ipynb) | Word frequency count, writing user input to a file (`string` module), merging two files line by line into a new file, reversing selected words |
| [`Py_Modules.ipynb`](Py_Modules.ipynb) | The `os` module: listing its functions, current working directory, removing files |
| [`Untitled.ipynb`](Untitled.ipynb) | Practice: line and word count, reading a user-chosen file N lines at a time, comparing two files, stripping `#` characters from a file |

## Sample files

`demo.txt` and `test.txt` are small text files the notebooks read from and write to.

## How to run

```bash
pip install jupyter
jupyter notebook
```

Run the notebooks from this folder so the relative paths to `demo.txt` and `test.txt` resolve. Some cells overwrite these files on purpose (write mode).
