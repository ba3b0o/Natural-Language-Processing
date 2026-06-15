# INFO498B course materials (AUT2024)

This repository contains course materials for INFO498B: Text Mining and Analytics. Please follow instructions below and on the Canvas site to complete project assignments.

You will need access to a laptop or desktop computer with internet access to complete these assignments. If you do not have regular access to a computer, please reach out to Student Services to discuss options.

We will be using python, git, and other command line tools. If you have never used the command line, I suggest reading a tutorial like [this one](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Understanding_client-side_tools/Command_line). If you have never used git/GitHub, please follow [this tutorial](https://docs.github.com/en/get-started/quickstart/hello-world) to get familiar. 

## Overview

Throughout this class, you will be collecting and analyzing text data. 

To *manage projects and coding assignments*, you will be using git and GitHub.

To *analyze data*, you will be using the command line and several NLP libraries in python. 

To *collect data*, you will be using various web APIs and/or web scraping technologies. Examples will be provided in the python programming language. 

First, you will need to set up a local development environment to enable your work. The instructions below use Anaconda for managing your python development environment. If you are super comfortable with another environmental manager, you are welcome to use it, though the instruction team will only be able to offer support to you if you are using the software and libraries described below. 

Any code that you turn in is expected to be written in python and run in the environment described in this repo. In other words, if you use libraries not discussed in class/in this repo, you may not receive credit for your work.

## Setting up your environment

You are welcome to follow these instructions prior to the first class session to set up your environment. I will also demonstrate during the first class session in case there are questions.

0. \*\*Windows only\*\* Install Windows subsystem for Linux: [https://learn.microsoft.com/en-us/windows/wsl/install](https://learn.microsoft.com/en-us/windows/wsl/install)

1. Fork this repository: [instructions](https://docs.github.com/en/get-started/quickstart/fork-a-repo)

    **Note:** You will first need to create a GitHub account if you do not have one. Follow [these](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) instructions to generate an ssh key for your account.

2. Clone your fork of the repository: Navigate to your fork in GitHub and copy the https or git URL. Open a command line prompt and navigate to the directory in which you will be cloning this repo. In all examples, I will assume the base directory is `~/git/AUT2024_INFO498B/`. So you would issue the following commands:

    ```bash
    cd ~/git/
    git clone git@github.com:<your_username>/aut2024_info498b.git
    ```

3. Set your `upstream` to this original repository:

   ```bash
   git remote add upstream https://github.com/lucylw/AUT2024_INFO498B.git
   ```

   This will allow you to later fetch updates from this repo when new projects are posted.

4. Install Miniconda: follow the instructions on [this page](https://docs.conda.io/en/latest/miniconda.html) to install Miniconda. Note: you must download the installer corresponding to your hardware! If you are on a Windows machine, use the Windows installer; if you are on a Mac laptop, make sure you download the installer that corresponds to your processor (M1 or Intel), etc.

5. Open a command line prompt and create a new conda environment using the following command:

    ```bash
    conda create -n info498b python=3.11 pytest jupyter
    ```

    Select "yes" when prompted to install packages.

6. Activate your new conda environment:

    ```bash
    conda activate info498b
    ```

7. Install other required libraries:

    ```bash
    cd ~/git/AUT2024_INFO498B/
    pip install -r requirements.txt
    ```

    Select "yes" where prompted.

8. Run tests to check your installation: From the base directory, run the following command:

    ```bash
    pytest test/check_install.py
    ```

    **Note:** this will take a bit of time because some additional files will need to be installed.
    
    If all tests pass and there are no errors, you should be good to go!

## Projects

Project descriptions are located in the specified subdirectories. Project 1 will become available on the first day of class. You may note that some projects are not yet visible. They will be published to the Github repository on assigned dates. To load these updates to your local machine, you can navigate to the base directory `~/git/AUT2024_INFO498B/` and run: 

```bash
git fetch upstream
git checkout main
git merge upstream/main
```

**READ**: Please note, this will attempt to merge any changes you made to existing files in your local copy of the git repository with changes to the original repo. **This is not always what you want!** As such, it is better not to make changes to the original project files. Rather, you should copy those files locally and rename them before making any changes. 

### Timeline

| Project   | Publish date | Due date     |
| --------- | ------------ | ------------ |
| [Project 1](project1/instructions.md) | Sep 25, 2024 | Oct 11, 2024 |
| Project 2 | Oct 9, 2024 | Oct 29, 2024 |
| Project 3 | Oct 23, 2024 | Nov 15, 2024 |
| Final project | Nov 13, 2024 | Dec 10, 2024 |

## Contact

This repository is maintained by the instructor, [Lucy Lu Wang](mailto:lucylw@uw.edu). Please reach out if you spot a bug.
 
