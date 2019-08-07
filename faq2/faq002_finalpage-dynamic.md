# How can I define different final pages for my Alfred experiment, depending e.g. on the answers of participants to specific questions?

If you already know how to create dynamic content in Alfred, this one is quite straightforward:

1. Define a custom class in Section 3 that creates a dynamic page, depending on your chosen conditions. Lets say you call that class `FinalQuestion`.
2. Use this class to define a page in Section 4. Lets say you call that page `p_fin`.
3. Add the command `exp.page_controller.append_item_to_finish_section(p_fin)` to the definition of the method `generate_experiment` in Section 4. If your page has a different name, make sure to enter the correct name instead of `p_fin`.

This is a minimal example of what your Sections 3 and 4 would look like with a dynamic customized final page. In this example, the content of the final page depends on participants' answer to the consent question from the first page of the experiment.

```python
#################################
### Section 3: Custom classes ###
#################################


class FinalQuestion(CompositeQuestion):
    def on_showing_widget(self):
        # load subjects' answer to the question "consent" on page "p1"
        consent = self._experiment.data_manager.find_experiment_data_by_uid('p1')['consent']

        # define the content of the text on this page depending on the subjects' answer
        if consent == 1: # if a subject chose "Yes"
            p_fin_text = TextElement("Text if consent is equal to 1.") 

        elif consent == 2: # if a subject chose "No"
            p_fin_text = TextElement("Text if consent is equal to 2.")

        # append the content to the page
        self.append(p_fin_text)


########################################
### Section 4: Experiment generation ###
########################################

class Script(object):
    def generate_experiment(self):
        exp = Experiment(EXP_TYPE, EXP_NAME, EXP_VERSION, EXP_AUTHOR_MAIL)

        # define first page
        p1 = CompositeQuestion(title=u"Hello World", uid="p1")
        
        p1_text = TextElement("This is a minimal example.", alignment="center") 
        p1_consent = SingleChoiceElement("Do you agree?", item_labels=["Yes", "No"], name="consent")
        p1.append(p1_text, p1_consent)

        # initialize last page
        # the page will be filled automatically by the on_showing_widget method.
        p_fin = FinalQuestion(title="Title of last page.")

        # add pages to experiment
        exp.page_controller.append(p1)
        exp.page_controller.append_item_to_finish_section(p_fin)

        return exp


generate_experiment = Script().generate_experiment
```
