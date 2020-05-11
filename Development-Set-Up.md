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




## Tests

## Issues and Pull Requests

## Continuous Integration Services

### CI Tests

### Code Coverage

### Changelog Enforcement

### Documentation Check

### Version Consistency

### Release

## Deployment