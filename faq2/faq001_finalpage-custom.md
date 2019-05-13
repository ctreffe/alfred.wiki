# How can I customize the final page of my Alfred experiment?

1. Design a page just as you would for any normal page of your experiment. Let's say this page is called `p_fin`.
2. Add the command `exp.questionController.appendItemToFinishQuestionGroup(p_fin)` at the end of the method definition of `generate_experiment` in Section 4 of your experiment. If your page has a different name, make sure to enter the correct name instead of `p_fin`.

This is a minimal example of what your Section 4 would look like with a customized final page:

```python
########################################
### Section 4: Experiment generation ###
########################################

class Script(object):
    def generate_experiment(self):
        exp = Experiment('web', expName, expVersion)

        # --- FIRST PAGE --- #
        p1 = CompositeQuestion(title=u"Hello World")
        p1_text = TextElement("This is a minimal example.", alignment="center")

        p1.addElements(p1_text)

        # --- LAST PAGE --- #
        p_fin = CompositeQuestion(title=u"Title of final page.")
        p_fin_text = TextElement("The final page can be designed like any other page.")

        p_fin.addElements(p_fin_text)

        # --- EXPERIMENT CONTROLS --- #
        # ------------------------------------------------------------------- #

        exp.questionController.appendItems(p1)

        exp.questionController.appendItemToFinishQuestionGroup(p_fin)

        return exp


generate_experiment = Script().generate_experiment
``` 