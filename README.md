<h1 align="center"><a href="https://pypi.org/project/pyterminal-emulator/">pyterminal-emulator</a> — a Linux-style terminal in any OS</h1>

<p align="center">
  <em>A Python package that simulates a Linux command-line environment on Windows and other operating systems.</em>
</p>

<p align="center">
  <a href="https://pypi.org/project/pyterminal-emulator/"><img src="https://img.shields.io/badge/PyPI-pyterminal--emulator-3775a9?style=flat-square&logo=pypi&logoColor=white" alt="PyPI" /></a>
  <img src="https://img.shields.io/badge/Python-3.x-3776ab?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-4fd1d6?style=flat-square" alt="Platform" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT License" />
</p>

---

## 🌟 Overview

**pyterminal-emulator** simulates a Linux command-line environment directly on your current
operating system. It is designed for:

- **Students** who cannot install Linux due to limited storage, unfamiliarity, or fear of
  breaking their system.
- **Developers** who want to build and test terminal-based tools with realistic command output.
- **Educators** who want to demonstrate a Linux CLI without a virtual machine or dual boot.

Commands like `cp`, `mv`, `chmod`, `git`, `curl`, `bash`, and `python` are handled by Python
functions in the package, using your real filesystem within a configurable base path.

---

## ✅ Features

- ✅ Simulates common Linux commands with real output
- ✅ Wraps Git, Curl, Wget, Bash, and Python workflows
- ✅ Implements core Unix file operations: `cp`, `mv`, `touch`, `ln`, `chmod`, `find`, and more
- ✅ Archive helpers: `tar`, `gzip`, and `zip`
- ✅ Root and guest user roles with a `sudo su` escalation flow
- ✅ Configurable prompt, base path, username, and password
- ✅ Pure Python, lightweight, and easy to extend

---

## 🛠️ Tech Stack

- **Language:** Python 3
- **Packaging:** `setuptools` / PyPI
- **Dependencies:** `requests`, `pycurl`
- **Modules:** standard-library `os`, `subprocess`, `shutil`, `tarfile`, `gzip`, `zipfile`

---

## 🚀 Installation

### From PyPI

```bash
pip install pyterminal-emulator
```

### From source

```bash
git clone https://github.com/aaravshah1311/pyterminal-emulator
cd pyterminal-emulator
python setup.py install
```

### Usage

Import the command module and wire commands into your own loop. `pyterminal-emulator/example.py`
contains a complete interactive REPL that demonstrates the intended pattern:

```python
from pyterminalx import commands as com

role = "guest"
user = "vm"
path = "C:\\"
basepath = "C:\\"

com.clear()
inp = com.inp(path, basepath, role, user)

if inp == "sudo su":
    role, user = com.sudo(password="kali", rootuser="user")
elif inp.startswith("ls"):
    com.ls(path)
elif inp.startswith("cd "):
    path = com.cd(inp, path, basepath)
```

Each command is a plain function, so you can expose only the commands you want and control access
by role in your own loop.

## 📋 Commands Supported

| Command   | Description                       |
| --------- | --------------------------------- |
| `ls`      | List directory contents           |
| `cd`      | Change directory                  |
| `pwd`     | Show current path                 |
| `mkdir`   | Make directory                    |
| `rm`      | Remove file/folder                |
| `whoami`  | Show current user role            |
| `sudo su` | Switch to root user               |
| `cp`      | Copy files                        |
| `mv`      | Move/rename files                 |
| `touch`   | Create empty files                |
| `head`    | Show top lines of a file          |
| `tail`    | Show last lines of a file         |
| `ln`      | Create symbolic links             |
| `find`    | Search files                      |
| `chmod`   | Change file permissions           |
| `tar`     | Archive and extract tar files     |
| `gzip`    | Compress and decompress files     |
| `zip`     | Compress files in .zip format     |
| `cat`     | Display file content              |
| `bash`    | Run bash scripts                  |
| `python`  | Run Python scripts                |
| `git`     | Git commands (clone, push, pull…) |
| `curl`    | Fetch from URL                    |
| `wget`    | Download from URL                 |
| `ifconfig`| Show network configuration        |
| `ping`    | Ping a host                       |
| `clear`   | Clear the terminal screen         |

## ✍️ Example Session

```text
chmod +x script.py
cp file.txt backup/
cd foldername
git clone https://github.com/username/repo.git
bash install.sh
python3 run.py
```

## 🎯 Use Cases

- 👨‍🎓 Teaching Linux CLI basics to beginners
- 💻 Building terminal-based apps without a Linux install
- 🧪 Testing Linux command-line tools
- 🎓 Student and educator projects

## ⚠️ Disclaimer

This project is for educational purposes only. It does not provide a full Linux shell or kernel.
It simulates Linux-like command execution using Python in a controlled environment and is not
meant to replace a real Linux system.

## 🤝 Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and follow the
[Code of Conduct](CODE_OF_CONDUCT.md).

## 📄 License

Released under the [MIT License](LICENSE.txt).

## 👤 Author

**Aarav Shah**

- GitHub: [@aaravshah1311](https://github.com/aaravshah1311)
- PyPI: [pyterminal-emulator](https://pypi.org/project/pyterminal-emulator/)
