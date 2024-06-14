# How to use RCT

# Installation Guide for PNNL-RCT
This section covers two methods for installing the PNNL-RCT: installing from source code via GitHub and installing via `pip`.

### Method 1: Installing from Source Code (GitHub)
To install the application from its source code, follow these steps:

#### Prerequisites
* Ensure you have Python 3.10 installed on your system. You can download it from [python.org](https://www.python.org/).
* Make sure Git is installed. You can download it from [git-scm.com](https://git-scm.com/).
* Ensure `poetry` is installed. You can install it by following the instructions on the [Poetry website](https://python-poetry.org/).
* Optionally, set up a virtual environment to avoid conflicts with other Python packages.

#### Steps
1. **Clone the Repository:**
Open a terminal or command prompt and navigate to the directory where you want to clone the repository. Then run the following command:

```shell
git clone https://github.com/pnnl/ruleset-checking-tool.git
```
2. **Navigate to the Project Directory:**
```shell
cd ruleset-checking-tool
```
3. **Install Dependencies Using Poetry:
Run the following command to install the project dependencies
```shell
poetry install
```
4. **Activate the Poetry Environemtn**:
```shell
poetry shell
```

5. **Run the first project evaluation with demo RPD files:**
```shell
rct229 evaluate -rs ashrae9012019 -f examples\chicago_demo\baseline_model.json -f examples\chicago_demo\proposed_model.json -f examples\chicago_demo\user_model.json -r ASHRAE9012019DetailReport
```

### Method 2: Installing via Pip
To install the application using `pip`, following these steps:

#### Prerequisites
* Ensure you have Python 3.10 installed on your system. You can download it from [python.org](https://www.python.org/).
* Optionally, set up a virtual environment to avoid conflicts with other Python packages.

#### Steps
1. **Create a Virtual Environment (Optional but Recommended):