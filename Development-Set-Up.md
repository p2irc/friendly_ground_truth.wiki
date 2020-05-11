# Development Set Up

## Setting up the environment
This project is developed using python3 and virtualenv environments.  To get started, from the root repository directory:

```bash
pip install -r requirements.txt
source /env/bin/activate
```

The main entry point for the program is run.py.  It has one command line argument, which is a `-debug` flag that enables logging.

```bash
python run.py -debug  #  The -debug is optional and enables logging output to the console
```

This will start the main program interface.

## Repository Structure
The root directory contains many files and folders, which are listed and described here.

- `application_icons/`
    - Contains the logo for the app in `.ico` format for executables, and a python script to convert it to `.icns` for mac
- `external_scripts/`
    - Contains various useful scripts for management of tasks related to the project, but not used directly by the software
- `requirements.txt`
    - Definition of the virtualenv environment
- `ubuntu/`
    - Contains scripts related to installing the software on Ubuntu
- `windows/` 
    - Contains scripts related to installing the software on Windows
- `docs/`
    - Contains documentation and scripts related to generating and checking documentation versions
- `friendly_ground_truth/`
    - The main application package
- `README.md`
    - Project readme
- `run.py`
    - The main entry point for the application
- `tests/`
    - Contains automated pytests for the project

## External Convenience Scripts
The `external_scripts` folder contains scripts that are useful when developing the software.

`embed_icon.py` is a python scripts that converts a png image into a 64 bit encoded string, and adds it as a variable to a specified `icon_strings.py` file.  The file for this project is located at `friendly_ground_truth/view/icons/icon_strings/py`.  This file is used to import byte string representations of the icons used in the application to remove the complexity of dealing with relative image paths for the executable.  

Use this script if you need to add a new icon to the project, then import the variable from the `icon_strings.py` file where you need them. Strings can be decoded for use with Tkinter as follows:

```python
import base64  # For encoding/decoding base 64 strings

from PIL import Image  # To load the image                                                        
from PIL import ImageTk as itk  # To allow Tkinter to use PNGs

# Import the icon byte string
from friendly_ground_truth.view.icons.icon_strings import icon_name
  
icon_data = Image.open(BytesIO(base64.b64decode(icon_name)))  # Convert the base 64 string to image and open with PIL                                                                        
icon_image = itk.PhotoImage(icon_data)    # Load the PNG for Tkinter
```

The `overlay_ground_truth.py` script allows you to overlay the output mask of the application with the original image for comparison.

## Tests
Tests are located in the `tests` folder in the root directory of the repository.  Testing is run using `pytest`, with the `pytest-mock` and `pytest-cov` modules as specified in the `requirements.txt` file.  

The folders inside the `tests` folder is structured to mirror the `friendly_ground_truth` folder, where ,for example, tests for code in a script in `friendly_ground_truth/controller/` should be found at `tests/controller/`.  

There should be one test file for each class in the project.  For example, a python script `friendly_ground_truth/controller/example.py`:

```python
class ClassOne():
    def a_func():
        ...

class ClassTwo():
    def another_func():
        ....
```
would have two test files associated with it: `tests/controller/test_class_one.py` and `tests/controller/test_class_two.py`

Within each test file, individual test cases should be defined by one function each, named `test_function_name_case()`.  This allows test cases to remain separate from each other.  Test cases related to similar functionality may be grouped together in test classes, for example having a test class for keyboard interaction test cases, and another class for mouse interaction cases.  

Pytest fixtures should be used to define any commonly used test set-up and mocking behavior.

See the [Code Style Guide](https://github.com/KyleS22/friendly_ground_truth/wiki/Code-Style-Guide) for details about documenting tests.

## Issues and Pull Requests
Bugs, feature requests, and other issues should be logged on the [Issues Page](https://github.com/KyleS22/friendly_ground_truth/issues).  When working on an issue, make a new branch from the development branch, make your changes, then make a pull request back to development.  The pull request will trigger Continuous Integration checks before merging back into development.

When a new version is ready for release, make a pull request with the master branch.  Additional checks will be run, and a code review is required.  Once the merge is complete, pushing a new tag in the form "vx.x.x" (see [Semantic Versioning](https://semver.org/) ) will trigger a release build.

## Continuous Integration Services
This project makes use of Github Actions to run Continuous Integration checks.

### CI Tests
The CI Tests action runs the automated pytest tests to ensure they all pass.  It will fail if even a single test fails.

### Code Coverage
Code coverage is computed with the following command `pytest --cov=friendly_ground_truth ./tests --cov-branch --cov-report=xml` and reported using [Codecov](https://codecov.io/).  This is used as a measure of how much of the code has been tested.  While it is good to strive for a higher percentage, this is not the only measure for code quality, and poor test cases outweigh a high code coverage rate.

### Changelog Enforcement
An action is run on Pull Requests to ensure that the changelog has been updated.  The changelog should reflect important changes and should be human readable by end-users.

### Documentation Check
An action is run to ensure that documentation generated by pdoc reflects the current version of the code base.  To generate new documentation:

```
cd docs
pdoc --html ../friendly_ground_truth
```

### Version Consistency
A check is run on new tags to ensure that the tag version, the code version, and the changelog version are all the same.

### Release
An action is run on new tags to build and deploy the project binaries to the [Releases Page](https://github.com/KyleS22/friendly_ground_truth/releases).

## Deployment
The project is distributed using [Pyinstaller](https://www.pyinstaller.org/) to generate OS dependent binaries.  The command used is `pyinstaller --windowed --hidden-import='PIL._tkinter_finder' run.py -n friendly_gt`

When the development branch is ready for a new release, use the following steps:

- Make sure the changelog is up to date
  - Changelog points should be simple and human readable, NOT JUST COMMIT MESSAGES
  - The newest version string should be the top entry (after the empty [Unreleased] entry)
- Updated the version number in `friendly_ground_truth/version_info.py`
- Re-generate the documentation
- Create a Pull Request to master
- Ensure all checks pass
- Review the code
- Merge
- Tag the master branch with the new version