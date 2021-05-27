
***
## Ubuntu
1. Download source code from [repository](https://github.com/harisreedhar/an_bluefox_extension/archive/refs/heads/master.zip)
1. Download [animation nodes headers](https://github.com/JacquesLucke/animation_nodes/releases/download/master-cd-build/animation_nodes_headers.zip)
1. Unzip source code
1. Unzip headers and put in the root of source directory
1. Blender 2.93 uses python 3.9 so install that. (using virtualenv or condaenv is recommended)
1. Install cython and numpy using ``pip install numpy cython`` or ``conda install numpy cython``
1. Then run command ``python setup.py build --export --noversioncheck``
***
