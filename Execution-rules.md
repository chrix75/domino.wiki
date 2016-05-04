# Execution rules

A step is launchable only if

* it isn't complete
* all its parents are complete. A step parent is a step is the source of the relationship `HAS_STEP`
* it hasn't any step parent and the container task is launchable

A task is launchable only if:

* it isn't complete
* all its task parents are complete. A task parent is a task is the source of the relationship `NEXT`
* it hasn't any task parent

![Launch cases](https://raw.githubusercontent.com/chrix75/domino/master/doc/images/launch_cases.png)
