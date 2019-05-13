# Installing Alfred 3 on MacOs

If you already have Python 3 installed, you can skip *Prerequisites 1*.


## Prerequisites 1: Python 3 (start from zero)

1. Install **Xcode** from the AppStore. <br>
(*Note: This is a big download (~6.5 GB) that can take a while even with a fast internet connection.*)

![Xcode-icon](http://www.the-experimenter.com/content/alfred/img/installation/xcode_store.jpg)
![Xcode-Installation](http://www.the-experimenter.com/content/alfred/img/installation/xcode_license_agreement.jpg)

2. Open the **terminal** app. You can find it by typing "terminal" into your spotlight search. <br>
It should look like this:

![terminal](http://www.the-experimenter.com/content/alfred/img/installation/new_terminal.jpg)

3. Add the commandline tools by executing the following line in terminal:

```bash
xcode-select --install
```

4. Install the **homebrew** package manager by executing the following command in terminal:
```bash
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

5. Install **Python 3** by executing the following command in terminal:

```bash
brew install python
```

## Prerequisites 2: Virtual Environment (if you have an up-to-date Python 3 installed)

6. Update the **pip** package, update the **setuptools** and install the package **virtualenv** by executing the following commands in terminal:
```bash
pip3 install --upgrade pip
pip3 install --upgrade setuptools
pip3 install virtualenv
```

7. Create a **virtual python environment** named **alfred3** by executing the following command in terminal:
```bash
python3 -m venv $HOME/.virtualenvs/alfred3
```

8. Activate the virtual environment by executing the following command in terminal:
```bash
source $HOME/.virtualenvs/alfred3/bin/activate
```
**Attention**: Your terminal must now show the activated alfred environment on the left side of the prompt. It should look like this:

![alfred-virtualenv](http://www.the-experimenter.com/content/alfred/img/installation/activated_virtualenv_mac.jpg)

## Installing Alfred

9. We are now ready to **install Alfred**. 
    - First, download the newest Alfred release from zenodo and extract the .zip archive by double-clicking on it. Link: [Alfred on zenodo](https://zenodo.org/record/2677731#.XNlzxtNLjBI) (where is the download button? [it's marked red here](https://i.imgur.com/wkPQzTX.png))  
    - Then **switch to the path** of your extracted folder in terminal and execute **setup.py** via python by pasting the following commands into terminal:

```bash
cd PATH-TO-FOLDER
python3 setup.py install
```

(*Hint: You can easily copy the path to the folder by right-clicking on it and then pressing the `option` key. Now you can see that `Copy "filename"` turns into `Copy "filename" as Pathname`.*)

# Testing your Alfred installation
Now you should test your Alfred installation. 

- Download the test experiment ([link: test_experiment.zip](http://www.e-scientifics.de/content/alfred/test_experiment.zip) **TODO: Update to Alfred 3**) and extract the archive. 
- Now, *inside your activated Alfred virtual environment*, switch to the path of the extracted folder and execute **run.py** via python by pasting the following commands into terminal:

```bash
cd PATH-TO-FOLDER
python run.py
```

The experiment should start in a new window and look like this:
![Test Experiment](http://www.the-experimenter.com/content/alfred/img/installation/test_experiment.jpg)

**Congratulations!** You have now successfully installed Alfred on your machine.

## Using Alfred in an IDE
If you use an IDE (Integrated Development Environment, e.g. PyCharm) and need to configure your python interpreter, you can find the correct python executable located under the following path:
```bash
~/.virtualenvs/alfred3
```

## Activating the Alfred virtual environment in terminal
Otherwise, you can always enter the Alfred virtual environment by executing:
```bash
source $HOME/.virtualenvs/alfred/bin/activate
```