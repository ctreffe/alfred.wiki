# How can I disable the "continue" button for a short period of time, when a subject enters a new page?

**Important**: This page uses the new terminology from Alfred 3 (See [[general changelog|whats_new_alfred3]] and [[overview of changed terms|names_changelog]])

Fortunately this is quite easy. Just add two paramters(defines the minimal amount of time that a su) and to the initialization of your `WebCompositePage()`:
- `minimum_display_time` defines the minimal amount of time that a page needs to be opne before a subject can click "continue"
- `minimum_display_time_msg` defines the message that is shown if a subject clicks on "continue" before the minimum display time is up.

A minimal example of how the Section 4 of your script.py might look:

```python
########################################
### Section 4: Experiment generation ###
########################################


class Script(object):
    def generate_experiment(self):
        exp = Experiment('web', expName, expVersion)

        # Add a simple test question with your new custom element

        test_page = WebCompositePage('Test Page', minimum_display_time=1, minimum_display_time_msg='Oops, that was too fast!')

        # Add question to experiment

        exp.page_controller.append_item(test_page)

        return exp


generate_experiment = Script().generate_experiment
```
