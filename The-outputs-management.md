# The outputs

## General

We've seen tasks and steps are configured thanks to parameters. 
The task parameters are the entry point with the user because they initialized parameters for the steps inside it. The parameters may be seen as inputs, they're read by the step before its start. 

Have inputs is fine but if a step works, it's to produce something:

* an output file
* a calculation
* ...

And this output may be used by other steps inside the same task: an output may initializes a parameter. It works like that:

1. A step finish its job
2. The step fills its outputs
3. If an output is linked with one or more parameters then those parameters are initialized

The moment when information are spread marks the difference between use an output or a paramater to initiliaze parameters. When a parameter is updated, all its linked parameters are initalized too. An output is only changed at the of end of the step working.

## Used as linker between tasks

Let's take a step back and think about the goal to have many tasks. A task uses the results (the outputs) of another one. For example, we have 3 tasks:

* the first one cleans data and produces a clean file and a report describing how much corrections have been done
* the second one take the clean file to search data from a database
* the third one email the clean task report

In the case above, we have: the task 2 and 3 begin when the first is over and those tasks use a different output.

![General chart](https://raw.githubusercontent.com/chrix75/domino/master/doc/images/outputs.png)

Let's glance:

* The input file data item is a task parameter input. Someone (or something) gives the path of the input file and this path is stored into the parameter of the task 1.
* The clean file data item is a task parameter for the clean file task because the place of this file must be known before it's generated *and* an output of the clean file task. *Note: The clean file data item is also a parameter for the process file task as input file.*

![Model view](https://raw.githubusercontent.com/chrix75/domino/master/doc/images/output_model.png)
