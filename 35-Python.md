

# references
* https://rhodesmill.org/brandon/
* https://www.fluentpython.com/

# python snippets
my common imports

```python
%config Completer.use_jedi = False
%matplotlib inline
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import scipy.interpolate

%load_ext autoreload
%autoreload 2

import ptvsd
ptvsd.enable_attach()
ptvsd.wait_for_attach()
breakpoint() or import pdb; pdb.set_trace() (for 3.6 or less)
```

**BELOW IS IN ABC ORDER**
# B

## building from source

* dependencies: [here](https://github.com/python/cpython/blob/main/.github/workflows/posix-deps-apt.sh)


# D

## decorator

* great detailed explanation: [here](https://gist.github.com/Zearin/2f40b7b9cfc51132851a)
* illustrating example:

![image](https://github.com/user-attachments/assets/fa61d461-27d5-4adb-9b40-c3821678c9bb)


## dictionary

* merge

```python
import itertools
d1 = {'a':1, 'b':2}
d2 = {'c':2, 'd': 4}
d3 = {'e':5, 'f':6}
ld = [d1, d2, d3]

dict(itertools.chain(*[d.items() for d in ld]))
or
dict(itertools.chain.from_iterable([d.items() for d in ld]))
dict(itertools.chain.from_iterable(d.items() for d in ld)) # no [ ] required
```

## digitize

Example: 
* `bins = [0, 1, 2, 3]`
* idx returned by `digitize(x, bins, right=False)`

    | `x` | $(-\infty, 0)$ | $[0, 1)$ | $[1, 2)$ | $[2,3)$ | $[3, \infty)$ |
    | :--: | :--: | :--: | :--: | :--: | :--: |
    | idx | 0 | 1 | 2 | 3 | 4 |

# E

## virtual environment setting
* A good practice is to set up a virtual environment local to the project (e.g. `.venv` as Poetry does. [Sample shell script](https://gist.github.com/xyise/abf01155ff034876c9f0058c8ab03078))
* To ensure the project modules accessible, install it using `pip install -e .`. For example, a set-up process would look like this: 
    ```
    source ./venv/bin/activate
    pip install -e .
    ```
* Before this, one has to set up `setup.cfg` (and/or `pyproject.toml`). The content of `setup.cfg` would look like this (for example, see [this](https://packaging.python.org/en/latest/guides/distributing-packages-using-setuptools/#python-requires), [this](https://setuptools.pypa.io/en/latest/userguide/datafiles.html))
    ```
    [metadata]
    name = my-project-name
    author = author name
    long_description = file: README.md
    ...

    [options]
    package_dir=
        = src
    include_package_data = True
    packages = find:
    python_requires = >=3.7
    install_requires =
        ipykernel>=6.0
        matplotlib>=3.0

    [options.packages.find]
    where=src

    [flake8]
    max-line-length = 100

    ```
# F

## folder structure
* src codes (i.e. those to be deployed) would be   
    `[project root]/src/python/[project folder]`
    or
    `[project root]/src/[project folder]
    For example, 
    * [project root] = git repo name
    * [project folder] = project name. 
    Two can be the same or different. 
* The project folder is what is referred in `import` statements. 
* The project should include the project folder in the path as default. 
* In VS code, make sure this folder is included in the python.analysis.extraPaths so that Intelli-Sense can detect them. 
* then, we can have `test`, `personal`, etc folders that use the project folder. 

# G

# J

## Jupyter: commit without outputs
See [this](https://stackoverflow.com/questions/28908319/how-to-clear-jupyter-notebooks-output-in-all-cells-from-the-linux-terminal)
* install `nbconvert`
* add the following into `.git/config` or `~/.gitconfig`

    ```
    [filter "strip-notebook-output"]
        clean = "jupyter nbconvert --ClearOutputPreprocessor.enabled=True --to=notebook --stdin --stdout --log-level=ERROR"
    ```
    Alternatively, run the following config setup command (to add it locally):
    ```
    git config --local filter.strip-notebook-output.clean "jupyter nbconvert --ClearOutputPreprocessor.enabled=True --to=notebook --stdin --stdout --log-level=ERROR"
    ```
* in the folder (or parent folder) containing notebooks, create `.gitattributes` with
    ```
    *.ipynb filter=strip-notebook-output
    ```
* add notebooks with command line `git add [folder of notebooks]` 

# K

## keyring: password management in windows

This library allows to store your password in Credential Manager (a Windows program)
* install keyring using pip
* set password e.g.

```python
import keyring
import getpass
username = 'abc'
password = getpass.getpass()
credential_name = 'MyCredential'
keyring.set_password(credential_name, username, password)
```

* This will create a credential in Credential manager
* to read from the saved password: 
```python
password = keyring.get_password(credential_name, username)
```


# L

## linting

* install flake8 and enable autopep8
* apply on save in the setting
* adjust the line lenghts etc


## list
* merge
results = list(itertools.chain(*result_list))

## logging

* finding all loggers: [here](https://stackoverflow.com/questions/53249304/how-to-list-all-existing-loggers-using-python-logging-module). In this way, we may change the logging level etc, programmatically. 

* my simple logger:
```python
logger = logging.getLogger()
handler = logging.StreamHandler()
handler.setFormatter(logging.Formatter('%(message)s'))
logger.addHandler(handler)
logger.setLevel(logging.INFO)
```


# M

## matplotlib

* An easy solution which avoids looping over date x-axis
```python
fig = plt.figure()
fig.autofmt_xdate()
```
* annotation: mix rel & coordinate: https://stackoverflow.com/questions/30311809/is-it-possible-to-anchor-a-matplotlib-annotation-to-a-data-coordinate-in-the-x-a

* font size
```
plt.rcParams['font.size'] = '16'
```

* rotation
```
plt.xticks(rotation = 45)
ax.tick_params(axis='x', labelrotation = 90)
```

* axis label formatting
```
# remove ticks and labels
axs[0, i].get_xaxis().set_visible(False)
# remove labels but keeps ticks
ax.tick_params(axis='x', which='both', bottom=False)
# do not change to scientific formatting
ax.ticklabel_format(useOffset=False, style='plain', axis='y')
```

# N

## numpy - parallelisation

When parallelisation does not seem to help much… 

https://stackoverflow.com/questions/30791550/limit-number-of-threads-in-numpy

```
export MKL_NUM_THREADS=1
export NUMEXPR_NUM_THREADS=1
export OMP_NUM_THREADS=1
```

# P

## packaging

* Follow [this site](https://packaging.python.org/tutorials/packaging-projects/)
* Add LICENSE, README.md and setup.py
* run 
```
python setup.py sdist bdist_wheel
```
The folders containing `__init__.py` are included in the package. So, to exclude, do not include `__init__.py` (e.g. personal test folders)

## pandas

* To split into multiple columns at once
df[['new_col1', 'new_col2']] =  df['col_to_split'].str.split('-', expand=True)

https://pandas.pydata.org/docs/reference/api/pandas.Series.str.split.html

* to get days

(df['col1']-df['col2']).dt.days


## plotly
* line & scatter: https://plotly.com/python/line-and-scatter/
* all columns: 
```
fig = px.line(df, x = df.index, y = df.columns, template = 'plotly_dark')
```
* template: see above example. 

## poetry

* to initialise a project: `poetry init`
* To create a project specific virtual environment
    ```
    poetry config virtualenvs.in-project true
    poetry install
    ```
* include the project src to the python path:
    * Let's say the project root folder is `/home/me/project_folder`
    * Your python source codes are in `src/my_project`.
    * Then, add the following line into `pyproject.toml`:
        ```
        package = [{include="my_project", from = "src" }]
        ```
    * This will create `/home/me/project_folder/.venv/lib/python3.x/site-packages/project_folder.pth` with its content
        ```
        /home/me/project_folder/src
        ```
    * To import a function in a module `/home/me/project_folder/src/my_project/my_module.py` in another module, import
        ```
        from my_project.my_module import [e.g. function name]
        ```
* install pre-commit hook: `poetry run pre-commit install --hook-type pre-commit --hook-type pre-push`
* sample pre-commit-config: [here](https://gist.github.com/xyise/4a7d585a7d1e68b24177b908df9ce658)

# R

## regular expression

* non-alphanumeric characters:
```python
str = 'abc  erefe.,!fe'
ptn = "[^0-9a-zA-Z]+"
print(re.findall(ptn, str))
print(re.split(ptn, str))
------- output ---- 
['  ', '.,!']
['abc', 'erefe', 'fe']
```
# T

## Tensor Flow basic
### vs numpy

| tensorflow | numpy | comments |
| :--: | :--: | :--: |
| `tf.constant([[1., 2., 3.], [4., 5., 6.]], dtype=tf.float32)` | `np.array([[1., 2., 3.], [4., 5., 6.]], dtype=float)` | immutable |
| `tf.Variable([[1., 2., 3.], [4., 5., 6.]])` | | mutable |
| `tf.transpose(x)` | `x.T` | `np.transpose()` as well |
| `tf.reduce_sum(x)` | `np.sum(x)` | |
| `tf.assign()` | `place` or `copyto` | in-place |
| `tf.assgn_add()` | `+=` | |
| `tf.linspace(-2, 2, 201)` | `np.linspace(-2, 2, 201)` | |
| `tf.newaxis` | `np.newaxis` | |

### auto diff

code: 

    # function
    def f(x):
        y = x**2 + 2*x - 5
        return y

    x = tf.Variable(1.0)
    print('f(x)', f(x))

    # define gradient (dy/dx)
    with tf.GradientTape() as tape:
        y = f(x)
    g_x = tape.gradient(y, x)

    print('df/dx', g_x)
   
output: 

    f(x) tf.Tensor(-2.0, shape=(), dtype=float32)
    df/dx tf.Tensor(4.0, shape=(), dtype=float32)

### Graph and Optimization

* Use tf.function decorator
* Make things a *graph* behind the scene

Code:

    @tf.function
    def my_func(x):
        print('tracing.\n')
        return tf.reduce_sum(x)

    x = tf.constant([1,2,3])
    print('** first time')
    print(my_func(x))
    print('** second time')
    print(my_func(5 * x))   
    
Output: 

    ** first time
    tracing.

    tf.Tensor(6, shape=(), dtype=int32)
    ** second time
    tf.Tensor(30, shape=(), dtype=int32)

### Module `tf.Module`

To save a class (variables, function graphes), etc

Create & Save

    class MyModule(tf.Module):
        def __init__(self, value):
            self.weight = tf.Variable(value)

        @tf.function
        def multiply(self, x):
            return x * self.weight

    mod = MyModule(3)
    mod.multiply(tf.constant([1,2,3,4]))

    save_path = './saved'
    tf.saved_model.save(mod, save_path)

reload

    reloaded = tf.saved_model.load(save_path)
    reloaded.multiply(tf.constant([1,2,3,10]))






# V

## vs code

* To show errors better in Jupyter Notebook (VS version): See [this](https://github.com/microsoft/vscode/issues/153839)
```
import traceback
try:
    raise Exception("ERROR HERE") # Some code that caused the exception/error
except:
    traceback.print_exc()
```

* To set python path to the terminal use `terminal.integrated.env.linux`

```
    "terminal.integrated.env.linux": {
        "PYTHONPATH": "${workspaceFolder}"
    }
```

# W

## warning
When doing Jupyter Notebook, having a lot of warnings annoying. To suppress them... 
```python
with warnings.catch_warnings():
    warnings.filterwarnings("ignore")
    CODES HERE
```