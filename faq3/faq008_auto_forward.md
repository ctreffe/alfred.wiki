# How can I set timelimit for a page?


For this purpose, you can use a custom page class named `WebTimeOutForwardPage()` in place of a normal `CompositePage()`. This class has the parameter `timeout`, where you can specify the timelimit (in seconds) after which a subject is forwarded to the next page.

This is a minimal example of what your Section 4 would look like with a WebTimeOutForwardPage:

```python
########################################
### Section 4: Experiment generation ###
########################################


class Script(object):
    def generate_experiment(self):
        exp = Experiment(EXP_TYPE, EXP_NAME, EXP_VERSION, EXP_AUTHOR_MAIL)

        # --- FIRST PAGE --- #
        p1 = WebTimeOutForwardPage(title="Hello World", timeout=10)    # using a timeout of 10 seconds
        p1_text = TextElement("This is a minimal example.", alignment="center")

        p1.append(p1_text)

        # --- EXPERIMENT CONTROLS --- #
        # ------------------------------------------------------------------- #

        exp.page_controller.append(p1)

        return exp


generate_experiment = Script().generate_experiment
```
