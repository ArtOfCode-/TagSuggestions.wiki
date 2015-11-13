TagSuggestions is a [Python][1] script made to take active questions from the [Stack Exchange API][2] and parse them, using the title, body, and tags to suggest new tags the question should be tagged with.

# Setup
To set the script up, you'll need to follow a few steps.

1. Dependencies
2. Command line
3. Application

## 1. Dependencies
TagSuggestions has one dependency: the `requests` module for Python. If you have `pip` installed, installing this is easy: simply run the command below.

    pip install requests --upgrade

This will install `requests` on your system, or upgrade it if you've got an old copy.

## 2. Command line
TagSuggestions must be launched from the command line, since it has a number of configuration options. This is the general syntax of the launch command:

    C:\Path\To\TagSuggestions\TagSuggestions> python main.py [-a | -i <ids>] [-s <site>]

[1]: https://www.python.org/
[2]: https://api.stackexchange.com/