Some behaviours I keep forgetting... when working vs code with python

# container

If vs-code container does not work well.. clear!
```
rm -rf ~/.vscode-server
```

# settings
* file association: to disable certain groups. 
	```
	"files.associations": {
        	"**/*.h.in": "plaintext"
    	},
	"[plaintext]": {
        	"editor.formatOnSave": false
    	},
    	```

* To disable json format
	```
	"json.format.enable": false
	```
* To disable latex format:
	```
    "[latex]": {
        "editor.formatOnSave": false
    }
	```
* linting: `python.linting.enable`, `python.linting.flake8Enabled`

* paths for intellisense: `python.analysis.extraPaths` (Note: `.` is the folder of the workspace)

* rulers: `"editor.rulers": [120],`
* restore windows: `"window.restoreWindows": "none",`
* wordwrap: `"notebook.output.wordWrap": true,`
* format:
  ```
    "editor.formatOnSave": false,
  "[latex]": {
    "editor.formatOnSave": true
  },
  "[python]": {
    "editor.formatOnSave": false,
    "editor.formatOnType": false,
    "editor.defaultFormatter": "ms-python.autopep8"
  },
  "autopep8.args": ["--max-line-length", "120", "--experimental"],
  ```
* things:
```
"python.analysis.autoImportCompletions": true,
"terminal.integrated.tabs.enabled": false,
"workbench.colorTheme": "Default Light Modern",
```

# intellisense
* tensorflow, keras: https://github.com/microsoft/pylance-release/issues/1066

# .evn
* to set environment variables. 

# path erros & PYTHONPATH

## using .env

* using `.env` file is a way to set additional default paths to `sys.path` list
 * if a single folder, put it into the folder root. for example, to include project_folder path, 
 ```
 MY_PROJECT_PATH=C:/home/me/project_path
 PYTHONPATH=${MY_PROJECT_PATH};${PYTHONPATH}
 ```
(or, simply `PYTHONPATH=${MY_PROJECT_PATH};.` ???)
* to not commit this. put this into `.gitignore` list. 
* ; vs : (win vs unix)

## PYTHONPATH and current working folder
(this is written in Windows environment)

* PYTHONPATH: a set of folders where the moules/packages are being searched
	* by default, it includes
		* the path of the module (py file) being executed
		* the standard modules under the python executable is location. For example, `lib`, `lib\site-packages`
	* by default, the project root folder is NOT included
* Current working folder: the folder from which python is executed. 

Examples: assuming no alterations have been made: 
* `python.exe` is located in C:\python_folder
* call python from C:\command_folder
* the following module (py file) is stored in C:\module_folder
```python
import os, sys
print('pythonpath')
for f in sys.path:
	print(f)
print('current working directory: ' + os.getcwd())
```
Then, we will see something like: 
```
python_paths
C:\module_folder
C:\python_folder\python38.zip
C:\python_folder\DLLs
C:\python_folder\lib
C:\python_folder
C:\python_folder\lib\site-packages
current working directory: C:\command_folder
```

# PYTHONPATH: debug vs non-debug modes

(the below behaviour was checked. but, I found it does not work sometimes. so, check/test it out.).

See 'Use of the PYTHONPATH variable' section [here](https://code.visualstudio.com/docs/python/environments)

* debug mode:
	* Create .env file in the project root folder
	* add additional paths to PYTHONPATH like below (';' separated for windows): `PYTHONPATH=C:\path;.`   (**not** `PYTHONPATH=C:\path;${end:PYTHONPATH}`)
	* This affects VS Code built-in Jupyter Notebook as well

* non-debug mode:
	* need to edit the terminal setting
	* search terminal.integrated.env
	* add the following (not double backslasshes)
	```
	"terminal.integrated.env.windows":{ 
		"PYTHONPATH":"C:\\path";${env:PROJ_DIR};${env:PYTHONPATH}"
		}
	```
	* restart vs code