# How can I dynamically control the display of whole pages?

There are two major ways to do this: 

1. Use a filter function and a simple switch at the end of Section 4
1. Define a custom class with a switch in the method `on_hiding_widget()`

Feel free to use the option that seems more straightforward to you.

# 1) Using a filter function

Download minimal example: [script.py](http://the-experimenter.com/content/alfred/minimal_examples/faq004b/script.py)

In Section 2 of your `script.py`, you can define *filter functions* that return `True` or `False`. These functions allow you to toggle the display of sections. You activate the toggle at the end of Section 4 using the command `Section.set_should_be_shown_filter_function(function)`, where `Section` is a placeholder for the name of your section and `function` is a placeholder for the name of your function.

In the example below, the display of Page 2 is toggled, depending on the answer to the question `p1_mc` on Page 1. We define two filter functions: One that returns `True` if the answer is "1" and `False` otherwise, and one that returns `True` when the answer is "2" and `False` otherwise.

This is what your script.py (starting from Section 2) would look like:

```python
#################################################
### Section 2: Global variables and functions ###
#################################################

EXP_TYPE = 'web'
EXP_NAME = 'Alfred Beispiel'
EXP_AUTHOR_MAIL = 'name@mail.com'
EXP_VERSION = '1.0'

# define filter function 1
def filter_condition1(experiment):
    cond_condition=experiment.data_manager.find_experiment_data_by_uid('page1')['p1_mc']
    if cond_condition == 1:
        return True
    else:
        return False

# define filter function 2
def filter_condition2(experiment):
    cond_condition=experiment.data_manager.find_experiment_data_by_uid('page1')['p1_mc']
    if cond_condition == 2:
        return True
    else:
        return False

#################################
### Section 3: Custom classes ###
#################################

# Section 3 is empty in this example, as we don't need to define a new custom class.

########################################
### Section 4: Experiment generation ###
########################################

class Script(object):
    def generate_experiment(self):
        exp = Experiment(EXP_TYPE, EXP_NAME, EXP_VERSION, EXP_AUTHOR_MAIL)

        # Define Page 1
        p1=CompositePage(title="Hello World", uid="page1")

        p1_text=TextElement("This is a minimal example.")
        p1_mc=SingleChoiceElement("Pick one option.",
                                    item_labels=["Option 1", "Option 2"],
                                    name="p1_mc", force_input=True)
        p1.append(p1_text, p1_mc)

        # define section for page 1
        start_section=SegmentedSection()
        start_section.append(p1)


        # Define Page 2
        p2=CompositePage(title=u"Page 2")
        p2_text=TextElement("You chose option 1.")
        p2.append(p2_text)

        # Define Page 3
        p3=CompositePage(title=u"Page 3")
        p3_text=TextElement(
            "This is page 3. If you see this right after the Hello World page, you chose option 2. Page 2 is not displayed in this condition.")
        p3.append(p3_text)

        # Define Two Question Groups, one containing both Pages 2 and 3, one containing only Page 3.
        main_section_a=SegmentedSection()
        main_section_a.append(p2, p3)

        main_section_b=SegmentedSection()
        main_section_b.append(p3)

        # Use filter functions
        main_section_a.set_should_be_shown_filter_function(filter_condition1)  # If filter_condition1 is True, mainQGa will be shown
        main_section_b.set_should_be_shown_filter_function(filter_condition2)  # If filter_condition2 is True, mainQGb will be shown

        # --- EXPERIMENT CONTROLS --- #
        # ------------------------------------------------------------------- #

        # All Question Groups are added here
        exp.page_controller.append(start_section, main_section_a, main_section_b)

        return exp


generate_experiment=Script().generate_experiment
```

# 2) Using a custom class with the on_hiding_widget method

Download minimal example: [script.py](http://the-experimenter.com/content/alfred/minimal_examples/faq004a/script.py)

You can define a custom class in Section 3 that works as a switch. The trick is to define the method `on_hiding_widget`, which contains code that gets run when the page is closed. Depending on previous answers, you can use this method to append customized compositions of the rest of the experiment. This flowchart illustrates the process:

![Custom Class Flowchart](http://www.the-experimenter.com/content/alfred/img/faq004-customclass-diagram.png)


This is what the Sections 3 and 4 of your `scipt.py` would look like when you use this solution.
```python
#################################
### Section 3: Custom classes ###
#################################

class StartPage(CompositePage):

    # Define dynamic actions on closing of the page
    def on_hiding_widget(self):

        main_section=SegmentedSection()  # Define an empty segmented section

        # Extract data from Page 1, Element p1_mc
        # Note that Page 1 is defined below in Section 4 using the StartQuestion class defined here
        condition=self._experiment.data_manager.find_experiment_data_by_uid('page1')['p1_mc']

        # Define Page 2
        p2=CompositePage(title="Page 2")
        p2_text=TextElement("You chose option 1.")
        p2.append(p2_text)

        # Define Page 3
        p3=CompositePage(title="Page 3")
        p3_text=TextElement("This is page 3. If you see this right after the Hello World page, you chose option 2. Page 2 is not displayed in this condition.")
        p3.append(p3_text)

        # If condition is "1", append both Page 2 and 3 to the main_section
        if condition == 1:
            main_section.append(p2, p3)

        # If condition is "2", append only Page 3 to the mainQG question group
        if condition == 2:
            main_section.append(p3)

        # Add the mainQG question group to the running experiment
        self._experiment.page_controller.append(main_section)




########################################
### Section 4: Experiment generation ###
########################################

class Script(object):
    def generate_experiment(self):
        exp = Experiment(EXP_TYPE, EXP_NAME, EXP_VERSION, EXP_AUTHOR_MAIL)

        # --- PAGE 1 --- #
        # Use the StartQuestion class defined above in Section 3 to create a page
        p1=StartPage(title="Hello World", uid="page1")

        # Define and add elements to the page as usual
        p1_text=TextElement("This is a minimal example.")

        p1_mc=SingleChoiceElement("Pick one option.",
                                    item_labels=["Option 1", "Option 2"],
                                    name="p1_mc",
                                    force_input=True)       # force_input needs to be true here for Alfred to correctly display
                                                            # the "continue" button at the end of the page instead of "end".

        p1.append(p1_text, p1_mc)

        # add p1 to experiment
        exp.page_controller.append(p1)

        return exp


generate_experiment=Script().generate_experiment

```
