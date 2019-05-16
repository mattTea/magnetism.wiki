> If we do not modify PYTHONPATH and avoid modifying sys.path programmatically, then the following is a major limitation of Python imports:

> When running a script directly, it is impossible to import anything from its parent directory.

[GAH](https://chrisyeh96.github.io/2017/08/08/definitive-guide-python-imports.html#absolute-vs-relative-import)

We have come across the pitfall above when trying to deploy the backend API to Heroku. We had to move the app.py to the route directory so that both Heroku local and our local machine could run the app without having import errors, however we then couldn't import from the app.py file. 
We rectified this by adding 

```
import sys
sys.path.append('.')
```

to the file where we wanted to import from app.py. This adds the root directory to the syspath which will then be found during the search of places that files can import from. 