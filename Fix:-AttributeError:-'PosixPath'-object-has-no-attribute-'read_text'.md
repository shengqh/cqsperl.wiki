When I tried to run caper to perform encode pipeline, it threw exception:

AttributeError: 'PosixPath' object has no attribute 'read_text'

After some research, I believed that I installed wrong pathlib library in my own python 3.7 library folder. Using default pathlib library should be enough. So, I uninstalled the pathlib and everything went fine.

```bash
pip3 uninstall pathlib
```