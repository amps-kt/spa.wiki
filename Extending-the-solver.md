# `solver.py`

Let's start at the beginning

```Python
"""Function to return a new Solver controller."""
def create(filename):
        return Solver(filename)

```

Nothing crazy happening here, a function takes in a filename and returns a Solver object built from that file. 

Moving on to the `Solver` class. Within the constructor method, an options_parser is created. That parser then parses the command line arguments which allow it to discern the `filename`, and `instance_options` as separate parameters used to import a model using the `import_model` function.


```Python
class Solver:

    def __init__(self, args):
        '''Constructs a Solver controller.

        Args: 
            args: Command line options.
        '''

        time_start = datetime.datetime.now()
        self.options_parser = Options_parser()
        self.options_parser.parse(args)
        self.model = import_model(
            self.options_parser.filename,
            self.options_parser.instance_options)
        self.model.time_start = time_start
```

Let's have a look at the `Options_parser` next.