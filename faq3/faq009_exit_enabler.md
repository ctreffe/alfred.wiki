# When closing the last page of a finished experiment, I get a warning about potential data loss. How can I disable this warning?

**Important**: This page uses the new terminology from Alfred 3 (See [[general changelog|whats_new_alfred3]] and [[overview of changed terms|names_changelog]])

If you get an unnecessary warning like this at the end of an experiment, you can use the custom class ExitEnabler. It works like this:

In Section 3 of your script.py, define the ExitEnabler:

```python
#################################
### Section 3: Custom classes ###
#################################


class ExitEnabler(Element, WebElementInterface):
    """
    Add this invisible element to any WebCompositeQuestion to allow easy leaving without warning message.
    """

    @property
    def web_widget(self):
        widget = "<script>$(document).ready(function(){glob_unbind_leaving();});</script>"
        return widget


```

In Section 4 of your script.py, add the ExitEnabler to the final page:

```python
########################################
### Section 4: Experiment generation ###
########################################


class Script(object):
    def generate_experiment(self):
        exp = Experiment('web', expName, expVersion)

        # Add a simple test question with your new custom element

        myTestQuestion = WebCompositePage("Test")

        element_test = ExitEnabler()

        myTestQuestion.add_elements(element_test)

        # Add question to experiment

        exp.page_controller.append_items(myTestQuestion)

        return exp


generate_experiment = Script().generate_experiment
```
