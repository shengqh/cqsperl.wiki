It was caused by installing pathlib into own path rather than using default pathlib from python 3.5+. Uninstall it solved problem.

```
PYTHONUSERBASE=/scratch/cqs/shengq2/pythonlib_3.7 pip3 uninstall pathlib
```