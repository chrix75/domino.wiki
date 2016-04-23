# How are parameters initialized?
There are 2 sorts of parameters:

* parameters are initialized by user: the **external** parameters
* parameters are initialized by the system: the **internal** parameters


## The external parameters
All parameters of a task are external hence provided by an user. 

![External task parameters](https://raw.githubusercontent.com/chrix75/domino/master/doc/images/external_task_parameters.png)

In the example above, we have a task to sort a CSV file. To do that, we need the sorting field keys, the input and result file path. Those data are provided either directly or indirectly provided by the user.

For the steps, their external parameters are initialized by the task. Remind the model, a parameter may initialize another one:
![Model](https://raw.githubusercontent.com/chrix75/domino/master/doc/images/processing_classes_v2.png)

In the case of our CSV sorting task, the parameters of the step that does the sorting are set by the task.

In the code, we should have:

    val myTask = ...
    myTask.updateParameter("parameterNameToChange", "parameterValue")`
    
The code above updates the task parameters and all others are linked by the `INITIALIZES` relationship in the Neo4J DB.


## The internal parameters
The internal parameters are computed by the system and those parameters are used by the steps. Take a look at our previous case for duplicates search:

![Duplicates Search](https://raw.githubusercontent.com/chrix75/domino/master/doc/images/duplicates.png)

The "sort file" steps create a file of which the user doesn't care. So, the user shouldn't provide where those files are saved. The system must configure itself the folder destination of these sorted files. For that, the system uses `ParameterGenerator`. Currently, those 2 generators are defined:

* `FilepathParameterGenerator` generates a file path.
* `PropertyParameterGenerator` gives the value of a property from a file.

In the model, a parameter generator is set by the `GENERATES` relationship.

![Generator Graph](https://raw.githubusercontent.com/chrix75/domino/master/doc/images/generator_graph.png)
