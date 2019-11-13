# Installing Alfred on MacOs

1. Install **Xcode** from the AppStore. <br>
(*Note: This is a big download (~6.5 GB) that can take a while even with a fast internet connection.*)

![Xcode-icon](http://www.the-experimenter.com/content/alfred/img/installation/xcode_store.jpg)
![Xcode-Installation](http://www.the-experimenter.com/content/alfred/img/installation/xcode_license_agreement.jpg)

2. Open the **terminal** app. You can find it by typing "terminal" into your spotlight search. <br>
It should look like this:

![terminal](http://www.the-experimenter.com/content/alfred/img/installation/new_terminal.jpg)

3. Install the **homebrew** package manager by executing the following command in terminal:
```bash
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
**Attention**: You might be asked to install the Xcode command line tools. The installation process will be started automatically and before you can proceed to install the Alfred dependencies the command line tools must be installed.

4. Install the latest version of **Python 2.7** and some **required packages** by executing the following commands in terminal:
```bash
brew install python@2
brew install cmake gcc libpng libtiff freetype
```
5. Install the package **qt 4** by executing the following commands in terminal. 
```bash
brew tap cartr/qt4
brew tap-pin cartr/qt4
brew install qt@4
```
At the end of the installation process, you get a little note, saying that **qt-webkit 2.3** was not installed due to security issues. Still, we need this component. To install it, execute the following command:
```bash
brew install qt-webkit@2.3
```
(**Note**: Currently, there is no other way to install Alfred on your Mac but to use qt4 and qt-webkit 2.3 in spite of potential security issues. Were are working on a solution.)

6. Update the **pip** package, install **pyside 1.2.2**, update the **setuptools** and install the package **virtualenv** by executing the following commands in terminal:
```bash
pip install -U pip
pip install pyside==1.2.2
pip install -U setuptools
pip install virtualenv
```
7. Create a virtual python environment named **Alfred** by executing the following command in terminal:
```bash
virtualenv --system-site-packages $HOME/.virtualenvs/alfred
```
8. Activate virtual environment by executing the following command in terminal:
```bash
source $HOME/.virtualenvs/alfred/bin/activate
```
**Attention**: Your terminal must now show the activated alfred environment on the left side of the prompt. It should look like this:

![alfred-virtualenv](http://www.the-experimenter.com/content/alfred/img/installation/activated_virtualenv_mac.jpg)

9. Now we need to install **additional packages** and finish the installation of **pyside** *inside this virtual environment* with these commands:
```bash
pip install xmltodict jinja2 couchdb pymongo==2.6 flask
pyside_postinstall.py -install
```

10. We are now ready to **install Alfred**. First, download Alfred ([link: alfred-0.2b5.tar.gz](http://www.e-scientifics.de/content/alfred/alfred-0.2b5.tar.gz)) and extract the archive by double-clicking on it. Then **switch to the path** of your extracted folder in terminal and execute **setup.py** via python by pasting the following commands into terminal: <br>
(*Hint: You can easily copy the path to the folder by right-clicking on it and then pressing the `option` key. Now you can see that `Copy "filename"` turns into `Copy "filename" as Pathname`.*)
```bash
cd PATH-TO-FOLDER
python setup.py install
```

## Testing your Alfred installation
Now you should test your Alfred installation. Download the test experiment ([link: test_experiment.zip](http://www.e-scientifics.de/content/alfred/test_experiment.zip)) and extract the archive. Now, *inside your still activated Alfred virtual environment*, switch to the path of the extracted folder and execute **run.py** via python by pasting the following commands into terminal:
```bash
cd PATH-TO-FOLDER
python run.py
```

The experiment should start in a new window and look like this:
![Test Experiment](http://www.the-experimenter.com/content/alfred/img/installation/test_experiment.jpg)

**Congratulations!** You have now successfully installed Alfred on your machine.

## Using Alfred in an IDE
If you use an IDE and need to configure your python interpreter you can find the correct python executable located under the following path:
```bash
~/.virtualenvs/alfred
```

## Activating the Alfred virtual environment in terminal
Otherwise, you can always enter the Alfred virtual environment by executing:
```bash
source $HOME/.virtualenvs/alfred/bin/activate
```