# Prerequisites
- Python 3.9+

All the following steps assumes that the Python is already installed and path / environment variables are properly set.
Tested in Windows 10 / Windows 11 / Ubuntu 24.04.<br>
These instruction steps are for command line / shell and does not cover how to do this in IDE (for example VS Code, PyCharm).


---
# 1. Create Python virtual environment
This step can be skipped if you have already set up virtual environment or want to install aiphoria system-wide.

Create Python virtual environment for storing libraries locally inside aiphoria directory.
It's also possible to install required libraries system-wide but using virtual environments
has multiple benefits:
- Easy to create multiple "setups" for different Python versions
- No need to install Python libraries system-wide
- Easier to replicate and track down issues with different library versions

NOTE: Last parameter (env) is the name of the directory where Python will install virtual environment
and this can be changed to another name if needed (e.g. name to reflect used python version)

```
python -m venv venv
```

---
# 2. Activate virtual environment
Windows:
```
venv\Scripts\activate.bat
```

Linux:
```
source venv/bin/activate
```

---
# 3. Install aiphoria package
aiphoria package can be installed using the IDE package control features or manually from command line. These steps assume that the Python has already been installed and environment variables are properly set.<br>

## 3.1. Install aiphoria from PyPi
```
pip install aiphoria
```


## 3.2. Install aiphoria from GitHub
```
pip install git+https://github.com/EuropeanForestInstitute/aiphoria.git
```

---
# 4. Run the showcase
This will run example scenario and generate output to directory "aiphoria_example" to users home directory.<br>
The output location can be defined by parameter **path_to_output_dir**.

Create a new text file and copy contents from below. Save the file as you like e.g. aiphoria_example.py.

```python
from aiphoria.example import run_example

run_example(remove_existing_output_dir=True)
```

Run the file from terminal/command prompt:
```
python aiphoria_example.py
```

---
# 5. Check the results
By default all output is generated to directory named "aiphoria_example" in users home directory. Each subdirectory in "output" is results for alternative scenario defined in data file (refer aiphoria documentation about scenarios).<br>
Output-directory will always contain at least directory "Baseline" that contains results for the baseline scenario results (if there is no other alternatives scenarios defined).<br><br>
If alternative scenarios are defined in data file (check sheet "Scenarios" in example data file):<br>
- Results for each alternative scenarios are created as subdirectories to "output" and have the same name as the alternative scenario 
<br>

In the next part we go through the example scenario step-by-step and explain what happens in each step.<br> 
<br>
Next part: [[Part 1 Example scenario explained]]

