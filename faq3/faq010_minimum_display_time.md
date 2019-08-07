# How can I disable the "continue" button for a short period of time, when a subject enters a new page?


Fortunately this is quite easy. Just add these two paramters to the initialization of your `WebCompositePage()`:
- `minimum_display_time` defines the minimal amount of time (in seconds) that a page needs to be open before a subject can click "continue"
- `minimum_display_time_msg` defines the message that is shown if a subject clicks on "continue" before the minimum display time is up.

A minimal example of how the Section 4 of your script.py might look:

```python
########################################
### Section 4: Experiment generation ###
########################################


class Script(object):
    def generate_experiment(self):
        exp = Experiment(EXP_TYPE, EXP_NAME, EXP_VERSION, EXP_AUTHOR_MAIL)

        # Add a simple test question
        test_page = WebCompositePage('Test Page', minimum_display_time=1, minimum_display_time_msg='Oops, that was too fast!')

        # Add question to experiment
        exp.page_controller.append(test_page)

        return exp


generate_experiment = Script().generate_experiment
```
