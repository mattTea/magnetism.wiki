### Background

pip is analogous to bundler in ruby, it list all the project dependecies and allows for easy one step installation of these.

There are some differences that we need to understand though:

There's a lot to unpack here ;)
- https://stackoverflow.com/questions/8726207/what-are-the-python-equivalents-to-rubys-bundler-perls-carton it look like we need to add all the required packages to a plain text file call `requirements.txt` and run the command `$ pip3 install -r requirements.txt`. We can check what is in this file with `$ pip3 freeze`.
