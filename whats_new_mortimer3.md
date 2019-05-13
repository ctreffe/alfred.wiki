# What's new in Mortimer 3?

Basically, we completely renewed Mortimer, leading to a new user interface and many new and improved functionalities.

Here are some of the most noticeable changes:

### New user management system 

- New users can register autonomously, but registration protected by a secret parole and the option to reset your password. 
- You can change your username and email adress.
- You can request to have your password reset

### New experiment management page
- Enhanced display of information
    - Prominent display of experiment start link, including one-click copying
    - Date of experiment creation
    - Date of first and last finished dataset belonging to the experiment
    - Display of experiment password, if you have set one
    - Display of the number of finished datasets across versions
- You now get a warning in the following cases:
    - You made changes to the script.py, but did not change the version number
    - The experiment title in the script.py and in mortimer don't match
    - The `EXP_AUTHOR_MAIL` in the script.py does not equal the email address in your mortimer account.

### Improved file management
- You can create directories and subdirectories belonging to your experiment
- You can upload now multiple files at once
- No one but you can access you files

### Separation of Web and Local experiments
- Web experiments hosted via mortimer and local experiments now save their data into different collections in the Alfred database ('web' and 'local'). This means that you can be completely sure with web experiments, that no accidental intermixture with different experiments can happen.
- If you run the same experiment as a web experiment and locally and want to download the data via mortimer, just create a 'Local Experiment' in addition to the 'Web Experiment' and merge the data with your favourite stats pRogram.

### Futurize old Alfred experiments
- You can make your old script.py compatible with Alfred 3 (and by doing so, Mortimer 3) with the click of a button!