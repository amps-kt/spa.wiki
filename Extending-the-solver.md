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

The `import_model` function is used inside the `Solver` constructor function. Also in the `Solver` constructor function and options_parser attribute is created using the `Options_parser` class constructor. The `Options_parser` class extends the `ArgumentParser` class which acts as the main entry point for command-line parsing in our program.


***


# `options_parser.py`

We create an argument parser using `_create_arg_parser` which is aware of all the possible arguments our program may be called with. It's then supplied with the array of arguments taken straight from the command line and converts those into usable `args` namespace/object that is used to further specify options and restrictions on our model.

```Python
    def parse(self, arguments):
        """Parses the user given command line arguments."""
        parser = self._create_arg_parser()
        args = parser.parse_args(arguments)
        self.filename = args.filename
        self.instance_options = self._get_instance_options(args)
        self.solver_options = self._get_solver_options(args)
        self.extra_constraints = self._get_extra_constraints(args)
        self.optimisation_options = self._get_and_check_orderings(parser, args)
        self._stability_requirements_check(
            parser, self.instance_options, self.extra_constraints)
```

This means that as long as the arguments are supplied from the client as a sequence of strings, they can be used with the existing parser to create the `args` namespace, which can then in turn create the appropriate `instance_options` object to be used in our new model creation function.


***


# `fileIO.py`

The file IO module exports one public function `import_model` which, given a filename and the given instance options, returns a completely initialised model.

Since I'm trying to avoid writing to a text file completely I would need to write a function which given the same data in a different format, returns the same completely initialised model. I already know what the text file looks like, and we just found out that if I format the command line arguments as a sequence of strings in my api request body, then I can use that as is to generate the `args` namespace.

```Python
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