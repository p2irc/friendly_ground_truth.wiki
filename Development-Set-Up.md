# Development Set Up

## Setting up the environment
This project is developed using python3 and virtualenv environments.  To get started, from the root repository directory:

```
pip install -r requirements.txt
source /env/bin/activate
```

The main entry point for the program is run.py.  It has one command line argument, which is a `-debug` flag that enables logging.

```
python run.py <-debug>  #  The -debug is optional
```

This will start the main program interface.

## Repository Structure
The root directory contains many files and folders, which are listed and described here.
- `friendly_ground_truth/`
    - This is the main application package containing the functional codebase for the project
    - See (Architecture)[https://github.com/KyleS22/friendly_ground_truth/wiki/Architecutre-Design] for a high level overview of the code structure
    - The `docs/html` folder contains generated python documentation for these modules.  They should be accesible [here](https://kyles22.github.io/friendly_ground_truth/)