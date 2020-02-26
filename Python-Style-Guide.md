# Python Style Guide

A Python software coding style guide on recommendations for consistency, reliability, robustness and maintainability.

We will follow [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html) and [pandas docstring guide](https://pandas.pydata.org/pandas-docs/stable/development/contributing_docstring.html) which describes python language and style rules with bad and good examples on how to code properly. Moreover, demonstrate the purpose of how to properly document a class, function or method to be used in conjunction with [Sphinx Docs Generator](http://www.sphinx-doc.org/en/master/) for auto-generated documentation from code docstrings.

* [Exceptions](#exceptions)
    * [Python Language Rules](#python-language-rules)
    * [Python Style Rules](#python-style-rules)
* [Class docstrings](#class-docstrings)
* [Function & Method docstrings](#function--method-docstrings)


# Exceptions


## Python Language Rules

| Rule                  | Recommendation                            |
|:----------------------|:------------------------------------------|
| `global` variables    | Avoid using global variables              |
| `list` comprehensions | Okay to use for simple and readable cases |
| `set` comprehensions  | Okay to use for simple and readable cases |
| `dict` comprehensions | Okay to use for simple and readable cases |


## Python Style Rules

| Rule                | Recommendation                                                                                                                                                              |
|:--------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Naming conventions  | Follow [naming convention](https://google.github.io/styleguide/pyguide.html?showone=Naming#3162-naming-conventions) rules for classes, methods, functions, variables, etc.  |
| Functions & Methods | End all functions and methods with a **return** statement including the \_\_init\_\_() constructor method                                                                     |
| Line length         | 100 characters                                                                                                                                                              |
| Parentheses         | Use in math operations, strings and logical operations only                                                                                                                 |
| Indentation         | 4 spaces                                                                                                                                                                    |
| Comments            | Document classes, functions and methods with three double quotes (""")<br>Document block and in-line comments with multiple single-line comments using the pound (#) symbol |


# Class docstrings

```python
class MyClass(object):
    """
    Brief description of what the class is for.
    
    Parameters
    ----------
    Document any instance attributes.
    
    Returns
    -------
    self : An instance of class MyClass.
    @rtype MyClass
    
    Raises
    ------
    Describe any errors or exceptions that may be raised by the constructor.
    
    Notes
    -----
    Document any important notes.
    
    See also
    --------
    Document any other methods or classes related to this method that the developer must be aware of.
    
    Examples
    --------
    Document any example of the usage of this method (optional).

    Bugs
    ----
    Document any known pending bugs.
    """
    
    def __init__(self):
        """
        Initialize attribute values.
        """
        
        # your goes here...
        
        return
    
    def example_method(self):
        """
        This docstring example is described in the next section.
        """
        
        # your code goes here...
        
        return
```


## Function & Method docstrings

```python
def example_function(self, x, y):
    """
    Brief description of what the function/method does.
    
    Parameters
    ----------
    x : str
        Describe argument x.
    y : list
        Describe argument y.
    
    Returns
    -------
    Describe value being returned (if any).
    @rtype type of each returned value (if any)
    
    Raises
    ------
    Describe any errors or exceptions that may be raised by this function/method.
    
    Notes
    -----
    Document any important notes.
    
    See also
    --------
    Document any other methods or classes related to this method that the developer must be aware of.
    
    Examples
    --------
    Document any example of the usage of this method (optional).

    Bugs
    ----
    Document any known pending bugs.
    """
    
    # code here...
    
    return
```


# References


* [PEP 8 -- Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/)
* [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)
* [pandas docstring guide](https://pandas.pydata.org/pandas-docs/stable/development/contributing_docstring.html)