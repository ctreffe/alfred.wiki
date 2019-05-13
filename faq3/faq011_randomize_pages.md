# How can I randomize the order of pages in a section for every participant?

The `Section` class has its own method for this: `Section.randomize()`. You can simply call this method after adding pages to your section. A minimal script.py with this feature could look like this:

```python
#################################
# - Section 1: Module imports - #
#################################

from alfred.page import *
from alfred.section import *
from alfred.element import *
from alfred.layout import *
from alfred.helpmates import *

from alfred import Experiment

#################################################
# - Section 2: Global variables and functions - #
#################################################
EXP_TYPE = "web"
EXP_NAME = "randomized_pages"
EXP_VERSION = "0.1"
EXP_AUTHOR_MAIL = "your_email@address.com"

#################################
# - Section 3: Custom classes - #
#################################

########################################
# - Section 4: Experiment generation - #
########################################


class Script(object):

    def generate_experiment(self):
        exp = Experiment(EXP_TYPE, EXP_NAME, EXP_VERSION, EXP_AUTHOR_MAIL)

        # --- Page 1 --- #
        # -------------------------------------- #

        page01 = WebCompositePage(title="Page 1")
        page02 = WebCompositePage(title="Page 2")
        page03 = WebCompositePage(title="Page 3")

        # ----------------------------------------------- #
        # Initialize sections
        main = SegmentedSection()

        # ----------------------------------------------- #
        # Append to main section #
        # ----------------------------------------------- #

        main.append_items(page01, page02, page03)

        main.randomize()

        # Append Main Group to Experiment
        exp.page_controller.append_item(main)

        return exp


generate_experiment = Script().generate_experiment

```