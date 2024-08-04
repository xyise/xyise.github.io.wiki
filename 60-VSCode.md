Some behaviours I keep forgetting... when working vs code with python

# container

If vs-code container does not work well.. clear!
```
rm -rf ~/.vscode-server
```

# C-Sharp, VS Code and C-Sharp
following [this](https://docs.microsoft.com/en-gb/dotnet/core/tutorials/with-visual-studio-code?pivots=dotnet-6-0)....

# dotnet commands


## Create

`dotnet new`

* new solution file: `dotnet new sln`
* new console project: `dotnet new console -o MyConsoleProj`
* new classlib project: `dotnet new classlib -o MyClasslibProj`
* for help: `dotnet new -h`
* for list of project templates (sln, console, classlib, etc): `dotnet new -l`

## Solution

A solution is a collection of projects.

* To add a project into the solution: `dotnet sln add MyClasslibProj/MyClasslibProj.csproj`
* for help: `dotnet sln add -h`

## Reference

Dependences should be sorted out

* To add the class project to the console project: `dotnet add MyConsoleProj/MyConsoleProj.csproj reference MyClassLibProj/MyClassLibProj.csproj`
* To add a NuGet package into a project: 
  * go to the project folder
  * `dotnet add package MathNet.Numerics`
  * If the intelisense does not work, just reload the window (duh...)

## Build & RUn

* To build, execute from the solution folder: `dotnet build`
* To run: `dotnet run --project MyConsoleProj/MyConsoleProj.csproj`
* to run unit test: `dotnet test MyTestProj/MyTestProj.csproj` (see [this](https://docs.microsoft.com/en-gb/dotnet/core/tutorials/testing-library-with-visual-studio-code?pivots=dotnet-6-0) for how to set up unit test projects.)

# VS Code Launch and Debug

## asset files

Supposedly, when a C-sharp file is opened first time, there should be a prompts to add 
two asset files (see below) under *.vscode* folder.  
If not, run '.NET: enerate Assets for Build and Debug'. from the VSCode palette.

Asset files: 
* *launch.json*: to set the debug run: Run -> Start Debugging (or F5)
* *tasks.json*: to set the build behaviour: Terminal -> Run Build Task (Ctrl-Shift-B)

## Debug

### Startup Project

* The startup project is set by setting the dll path at the *program* setting in *launch.json*. 
* This is equivalent to *Set as Startup Project* in the standard Visual Studio. 

### Terminal input

To accept terminal inputs during debugging sessions, set the *console* setting to *integratedTerminal* in *launch.json*

### Unit Test error

* To set up unit tests, follow [this](https://docs.microsoft.com/en-gb/dotnet/core/tutorials/testing-library-with-visual-studio-code?pivots=dotnet-6-0).
* To debug, one can click CodeLens test buttons (e.g. Debug All Tests) in the test cs file. 

![test](https://user-images.githubusercontent.com/37038999/168449409-0576a82c-6ad1-4b38-ad96-80399197037a.png)

![image](https://github.com/user-attachments/assets/043f529b-acac-4532-a594-d6ffa5e98d9f)


* But there seems to be an **error** of looking for 'ref' folder. To fix this, use *Omnisharp: Use Modern Net* in the settings. 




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