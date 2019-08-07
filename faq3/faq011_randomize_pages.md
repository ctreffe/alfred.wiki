# How can I randomize the order of pages in a section for every participant?

The `Section` class has its own method for this: `Section.randomize()`. You can simply call this method after adding pages to your section. 

This is a minimal example of what your Section 4 would look like with a randomized section:

```python
########################################
# - Section 4: Experiment generation - #
########################################


class Script(object):

    def generate_experiment(self):
        exp = Experiment(EXP_TYPE, EXP_NAME, EXP_VERSION, EXP_AUTHOR_MAIL)

        # create some test pages
        page01 = WebCompositePage(title="Page 1")
        page02 = WebCompositePage(title="Page 2")
        page03 = WebCompositePage(title="Page 3")

        # initialize section and append pages
        main = SegmentedSection()
        main.append(page01, page02, page03)

        # randomize page order in section
        main.randomize() 

        # append section to experiment
        exp.page_controller.append(main)

        return exp


generate_experiment = Script().generate_experiment

```