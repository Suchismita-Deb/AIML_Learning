Python 3.11+, Os, Shell, Git, Editors, GPU drivers.   

Virtual envs and package managers - Virtual environments isolate package versions per project. Without them, upgrading PyTorch for one project can break another that depends on an older version. Package Managers - uv, pnpm, cargo, juliaup.

Verify the GPU access with CUDA/MPS and run a test tensor - CUDA is NVIDIA's parallel computing platform that lets you run matrix operations on thousands of GPU cores simultaneously. PyTorch and TensorFlow use it under the hood. 

There are 4 layer stack - system,package, runtimes and AI libraries(PyTorch, JAX, Transformers).



torch.cuda.is_available() returns True if PyTorch can access CUDA GPUs. On Apple Silicon, use torch.backends.mps.is_available() for Metal Performance Shaders.
### Installation.

**System Set up**.

```bash
xcode-select --install
brew install git curl wget
```

The **xcode command line tool** and include git, c/c++, sdk and build tool. It is IDE in the mac like the VScode and Intellije. In the potlight search we can search for the app.
xcode-select → Manages the active Xcode developer directory.

**Python Set up.**

uv — it's 10-100x faster than pip and handles virtual environments automatically.
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
brew install uv
```
```bash
# Create a virtual env.
sdeb@MAC-MVGCYYXT6H ~ % uv venv
# Using CPython 3.12.16
# Creating virtual environment at: .venv
# Activate with: source .venv/bin/activate
Activate with: source .venv/bin/activate

sdeb@MAC-MVGCYYXT6H ~ % source .venv/bin/activate
# The virtual env set up.
(sdeb) sdeb@MAC-MVGCYYXT6H ~ % 

# Install the libraries.
uv pip install numpy matplotlib jupyter
```

To verify run the python progran.

In the terminal write the python3 and it will run the python script.
```py
(sdeb) sdeb@MAC-MVGCYYXT6H ~ % python3
Python 3.12.16 (main, Dec  1 2026, 15:46:38) [Clang 23.1.3 ] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> import sys
>>> print(f"Python {sys.version}")
Python 3.12.16 (main, Dec  1 2026, 15:46:38) [Clang 23.1.3 ]
>>> 
>>> import numpy as np
>>> print(f"NumPy {np.__version__}")
NumPy 2.5.5
>>> 
>>> a = np.array([1, 2, 3])
>>> print(f"Vector: {a}, dot product with itself: {np.dot(a, a)}")
Vector: [1 2 3], dot product with itself: 14
>>> 
```
Nvidia Cuda is not in MAC M5.

Install the build - `uv pip install torch torchvision torchaudio`

```bash
sdeb@MAC-MVGCYYXT6H ~ % uv pip install torch torchvision torchaudio
Resolved 14 packages in 514ms
Prepared 9 packages in 21.36s
Installed 9 packages in 120ms
 + filelock==4.5.1
 + fsspec==2026.9.0
 + mpmath==1.3.0
 + networkx==3.7
 + setuptools==84.2.1
 + sympy==1.14.0
 + torch==2.15.0
 + torchaudio==2.11.1
 + torchvision==0.29.2
```

The virtual env is created and to get the list of the virtual envs - `ls -la ~/.venv` the files and the directory in the venv.

```bash
sdeb@MAC-MVGCYYXT6H ~ % ls -la ~/.venv
total 24
drwxr-xr-x  10 sdeb  staff   320 10 Dec 18:56 .
drwx------+ 35 sdeb  staff  1120 12 Dec 14:34 ..
-rw-r--r--   1 sdeb  staff     1 10 Dec 18:55 .gitignore
-rw-rw-rw-   1 sdeb  staff     0 10 Dec 18:56 .lock
drwxr-xr-x  59 sdeb  staff  1888 12 Dec 14:33 bin
-rw-r--r--   1 sdeb  staff    43 10 Dec 18:55 CACHEDIR.TAG
drwxr-xr-x   3 sdeb  staff    96 10 Dec 18:56 etc
drwxr-xr-x   3 sdeb  staff    96 10 Dec 18:55 lib
-rw-r--r--   1 sdeb  staff   187 10 Dec 18:55 pyvenv.cfg
drwxr-xr-x   6 sdeb  staff   192 10 Dec 18:56 share
sdeb@MAC-MVGCYYXT6H ~ % 
```

To get the absolute location of the venv - `realpath ~/.venv`

```bash
sdeb@MAC-MVGCYYXT6H ~ % realpath ~/.venv
/Users/sdeb/.venv
```

To activate the env `source ~/.venv/bin/activate` and the terminal initially was in `sdeb@MAC-MVGCYYXT6H ~ %` and the env it will be in `(.venv) sdeb@MAC-MVGCYYXT6H ~ %`

In MAC `~ = /Users/sdeb` so when we do the source to activate the `~/.venv/bin/activate`
To verify the env is active `echo $VIRTUAL_ENV` the output - `/Users/sdeb/.venv`

To see all the packages installed in the env - `uv pip list` and it will return the packages.


```
sdeb@MAC-MVGCYYXT6H ~ % source ~/.venv/bin/activate
(sdeb) sdeb@MAC-MVGCYYXT6H ~ % uv pip list
Package                   Version
------------------------- ----------
anyio                     4.16.0
appnope                   1.0.0
argon2-cffi               25.1.0
cycler                    0.12.1
debugpy                   1.8.22
defusedxml                0.7.1
executing                 2.3.0
```
`uv pip freeze > ~/Documents/Python-Projects/projectAI/requirements.txt`

The env has the files installed and it will store the version and put in the requirements.txt file in the new package.

The file will be in the env package in the projectAi folder in document and `cat ~/Documents/Python-Projects/projectAI/requirements.txt` to get the list of the files.

In the document folder a package of the project is created and the env is set and to see the .venv package in mac we need (CMD + Shift + .) and it will show the files.

When the files is in the package then `uv pip install -r requirements.txt` it will install all the package.

The command to see the output - `(projectAI) sdeb@MAC-MVGCYYXT6H projectAI % nano check_gpu.py`

The nano file.
```py
import torch

print(f"PyTorch version: {torch.__version__}")

print(f"CUDA available: {torch.cuda.is_available()}")

print(f"MPS available: {torch.backends.mps.is_available()}")

if torch.cuda.is_available():
    print(f"GPU: {torch.cuda.get_device_name(0)}")

if torch.backends.mps.is_available():
    print("Apple Silicon GPU is available!")

    # Create a tensor on the GPU
    x = torch.tensor([1, 2, 3], device="mps")

    print(f"Tensor: {x}")
    print(f"Device: {x.device}")
```


To run the project to get the output.
```bash
(projectAI) sdeb@MAC-MVGCYYXT6H projectAI % python3 check_gpu.py
PyTorch version: 2.15.0
CUDA available: False
MPS available: True
Apple Silicon GPU is available!
Tensor: tensor([1, 2, 3], device='mps:0')
Device: mps:0
(projectAI) sdeb@MAC-MVGCYYXT6H projectAI % 
```