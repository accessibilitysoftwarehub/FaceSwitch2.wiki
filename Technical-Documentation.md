Hey this page is focused on the technical documentation, which will be dedicated to developers whom want to continue this software. This page is so developers can learn how to deal with the common problems that we've had during development.

# 1. Git Clone

In order to use this setup you'll need to know what Git is. Easy enough to Google, but once you know the basics. Then this 
command will come most useful: 
```git 
git clone https://github.com/accessibilitysoftwarehub/FaceSwitch2.git
```

# 2. Anaconda

You will need this program to run the python scripts with a virtual environment.
This virtual environment is used to import libraries as a temporary directory so it isn't installed to the permanent storage of your computer. This is aimed for ease of use, so that you don't have to deal with downloading / installing packages individually - this is because all the packages will be installed for you because of a pip file which contains all the packages required for the program to work properly. To use the virtual environment you'll need to open Anaconda Prompt... and then type this command:
1. 
```anaconda
cd C:\Users\user\Desktop\FR\FaceSwitch2
```
2. 
```anaconda
pipenv shell
```
3. 
```anaconda
pipenv sync
```
4. 
```anaconda
python main.py
```

# 3. 
