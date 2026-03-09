# Python Introduction

Python is a coding language that combines versatility (making the computer do exactly what you want it to do) with abstraction (not having to know the exact inner workings of your code, just the results), making it ideal for scientists that just want to calculate the results of their research. In our case, we will be using it to visualize, process and extract information from brain signals to the best of our abilities.

The most important logic behind Python is that it allows for Object Oriented Programming and Procedural Programming. Objects refer to being able to combine information as values and functionality (processing of the values) in the same variable. On the other hand, procedural programming allows for a more streamlined approach, separating the entire code into blocks that perform a single task.

## Installing Python

Downloading Python differs based on the Operating System (OS) your computer has. That's why:

- **Windows** → Follow the steps in the video: [Windows Python Installation + Python+Jupyter Setup](https://youtu.be/H-V7uB-pSu0)
- **Mac** → Follow the steps in the video: [MacOs Installation](https://youtu.be/4QuPoD9wLj8)
- **Ubuntu/Debian** → Follow the steps in the video: [Linux Installation](https://youtu.be/IAco2SSuGms)

Installation should be relatively easy, so we would appreciate it if you could try it on your own. In the case it feels like too much, do not hesitate to come with questions.

Some OS (e.g. Ubuntu) might have Python pre-installed. As for the version, you can choose the recommended one for your case, or experiment with an earlier one, but not below version 3.11.

## Setting up a Virtual Environment

Together with Python comes a tool called **venv**, which allows you to create isolated environments for your projects. Think of it as a separate folder where all the packages for a specific project live, keeping them from interfering with each other or with the rest of your system. It is good practice to always work inside a virtual environment.

To create one, navigate to your project folder in the terminal and run:

```bash
python -m venv env
```

This will create a folder called `env` inside your project. To start using it, you need to activate it. The command differs slightly depending on your OS:

- **Windows** → `env\Scripts\activate`
- **Mac/Linux** → `source env/bin/activate`

You will know it is active when you see `(env)` at the beginning of your terminal line. From this point on, any package you install will live inside this environment and not affect anything else on your computer. To deactivate it when you are done, simply run:

```bash
deactivate
```

## Installing Packages

**Once your environment is active**, you are ready to install packages. Together with Python comes a package manager called pip (Pip Installs Packages). Through pip you are able to download other people's code (called modules) and use it in your own project. Even though everyone can make a module, some modules have maintained a good enough audience to become essential for anyone interested in brain signals. Some examples are `numpy`, `matplotlib`, `scikit-learn`, `mne`, `pytorch` and `tensorflow`.

To install any module, run the following in your terminal (with the environment active):

```bash
pip install <package_name>
```

## Installing and Running Jupyter

Jupyter is a little different from a typical module, but can also be installed through pip. It is a coding environment which makes the code a little more modular. Its architecture allows for easier exploration and experimentation before deployment of the final code as a standalone unit. It allows you to see the results of blocks of code (called cells) and explore with greater ease different cases.

With your virtual environment active, install it by running:

```bash
pip install jupyter
```

After the installation is complete, launch it with:

```bash
python -m jupyter notebook
```

This command works the same way on Windows, Mac and Linux. It should prompt you to either open a link or will pop up a new window in the browser of your choice.

> **Note:** A Jupyter dashboard should appear in your browser, showing your project files and allowing you to create or open notebooks.

If all is set and done, you should have no problems playing with Python either through the Jupyter notebooks or in any other way. Attached should also be a simple notebook file (`*.ipynb`) containing some cells. Try and run it to check that everything is good to go. Get acquainted with the environment and then come and meet us as well :)
