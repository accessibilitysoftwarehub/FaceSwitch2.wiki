Hey this page is focused on the technical documentation, which will be dedicated to developers whom want to continue this software. This page is so developers can learn how to deal with the common problems that we've had during development.

# 1. Git Clone

In order to use this setup you'll need to know what Git is. Easy enough to Google, but once you know the basics. Then this 
command will come most useful: 
```git 
git clone https://github.com/accessibilitysoftwarehub/FaceSwitch2.git
```

# 2. Anaconda

You will need this program to run the 3.6.7 python scripts with a virtual environment.
This virtual environment is used to import libraries as a temporary directory so it isn't installed to the permanent storage of your computer. This is aimed for ease of use, so that you don't have to deal with downloading / installing packages individually - this is because all the packages will be installed for you because of a pip file which contains all the packages required for the program to work properly. To use the virtual environment you'll need to open Anaconda Prompt... and then type this command:
```anaconda
cd C:\Users\user\Desktop\FR\FaceSwitch2
```
```anaconda
pipenv shell
```
```anaconda
pipenv sync
```
```anaconda
python main.py
```
or instead of the last 3 commands after changing directory to the Face Switch directory you can enter:
```anaconda
pipenv run python main.py
```
# 3. 
