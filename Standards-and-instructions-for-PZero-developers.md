# Importing modules

**Do not import modules in a generic way** (e.g `import numpy`)!

Import classes as `from <module> import <class>` or `from <module> import <class as ...>` to avoid importing a lot of non-necessary classes.

This could also make easier the distribution with PyInstaller.

See examples in [pzero.py](https://github.com/gecos-lab/PZero/blob/master/pzero.py), [helper_dialogs.py](https://github.com/gecos-lab/PZero/blob/master/pzero/helper_dialogs.py), and [boundary_collection.py](https://github.com/gecos-lab/PZero/blob/master/pzero/boundary_collection.py).

For VTK we do as [explained here](https://vtk.org/doc/nightly/html/md__builds_gitlab_kitware_sciviz_ci_Documentation_Doxygen_PythonWrappers.html). [@gbene](https://github.com/gbene) made a quick helper script (published in https://github.com/gecos-lab/PZero/commit/7b8074f8ba0c1b7ea2faae4d08ba7268a2bdb2a8) that, given a name, returns the correct `from ... import ...` VTK statement. The script can be used directly from the terminal:

```
../PZero/helper_scripts$ python vtk_search.py <vtk module>
```

So for example:

```
../PZero/helper_scripts$ python vtk_search.py vtkPoints
from vtkmodules.vtkCommonCore import vtkPoints

../PZero/helper_scripts$ python vtk_search.py vtkPointCloudWidget
from vtkmodules.vtkInteractionWidgets import vtkPointCloudWidget
```