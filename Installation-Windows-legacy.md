# Installing Alfred on Windows

1. Download the latest version of Python 2.7 from [here](https://www.python.org/downloads/windows/).
2. Install Python 2.7 on your machine. During the installation process, make sure to choose **"Add python.exe to Path"**. The picture belows shows what the corresponding screen looks like. Apart from that, you can use the default settings for the installation. 

![Python Installation](http://www.the-experimenter.com/content/alfred/img/installation/python_installation.png)

3. Open the terminal with administrator privileges (search for `CMD` using the windows search and select "execute as administrator"). You should now see the following window:

![Terminal](http://www.the-experimenter.com/content/alfred/img/installation/windows_terminal.png)

4. Make sure that you have the latest version of the package manager pip installed by typing the code below into the terminal and pressing enter.
```
python -m pip install --upgrade pip
```
5. Install the required packages by typing the code below into the terminal and pressing enter.
```
pip install couchdb jinja2 pyside xmltodict flask
``` 
6. Install pymongo 2.6 by typing the code below into the terminal and pressing enter.
```bash
pip install pymongo==2.6
```
7. Download the latest version of Alfred from [here](http://www.e-scientifics.de/content/alfred/alfred-0.2b5.win32.msi) and install it using the default settings.


## Testing your Alfred Installation

Once you have installed Alfred, you should run a test experiment to make sure that nothing went wrong.

1. Download the test experiment from [here](http://www.e-scientifics.de/content/alfred/test_experiment.zip).
2. Execute the file **run.py**.

The experiment should start in a new window and look like this:


![Test Experiment](http://www.the-experimenter.com/content/alfred/img/installation/test_experiment.jpg)


**Congratulations!** You have now succesfully installed Alfred on your machine.

