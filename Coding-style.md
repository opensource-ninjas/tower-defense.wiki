Intro
Why should we care about code styles? Isn’t it enough that our code works? Well, there are a couple of reasons to care about our code styles. The first is consistency. Any large code base with multiple team members should look as if only one programmer wrote it. If a team agrees on a given style it can help keep the code consistent. Our brains are designed to identify patterns. We can reduce the noise level in our code by establishing patterns: fanatical consistency with whitespace, variable naming, and other syntax conventions. These patterns allow us to work more quickly, and to more clearly identify our intent. Suddenly problems stand out and we can rapidly address them. So if everyone follows the same styles this helps keep source control changes to a minimum and easy to read.

IF YOU SEE SOMETHING WRONG FIX IT (smile)

And if you do not agree with something, raise the issue to public opinion.

## PEP 8
We follow all the of PEP 8 standard. You can check your code with running [flake8](http://flake8.pycqa.org/en/latest/).

## Imports
* Sort short to long import lines.
* Separate to three sections (in this order), in which there are a finer 2 sub-sections of regular import and "from..import" statements:
  * Python standard libs.
  * 3rd party libs.
  * Our own libs.
    * Libs from outside the current module
    * Libs from the current module
* Add a line of space between the first import statement and the comment at the head of the file (if such comment exists).
* Group module related imports.
* When you import a lot of things and line reaches more the PEP8 limit, you should surround the imports with brackets for improving the readability. For example:
```
from bla import (a,
                 b)  
```
## Long lines
* Long functions declarations - every parameter should be in a new line.
* Don't break a line at a function call, break it after.
##Object Naming
Name your functions, parameters, variables, classes & modules as uniquely as possible to ease on future debugging and better readability for fellow programmers.
##New non-default functionalities
If you are adding new non-default functionalities, E.G. - a new variable to an existing function. Please take into consideration that other functions using this function are not aware of this new functionality, so the new variable should always be 'False' or 'None' by default.
