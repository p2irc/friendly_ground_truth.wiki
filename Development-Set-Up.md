# Development Set Up

## Setting up the environment
This project is developed using python3 and virtualenv environments.  To get started, from the root repository directory:

```
pip install -r requirements.txt
source /env/bin/activate
```

The main entry point for the program is run.py.  It has one command line argument, which is a `-debug` flag that enables logging.

```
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