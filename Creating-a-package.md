# ClowdFlows packages #

ClowdFlows **packages** are used to transfer widget descriptions from one installation of ClowdFlows to another. It is not necessary for a widget to belong to a specific package. It is recommended that you create widgets within packages if you wish to transfer these widgets to the public installation of ClowdFlows or if you want someone else to use your work without the headache of registering each widget in the administration panel in a particular ClowdFlows installation.

To start a new package from a template use the built-in management command like this:

```bash
python manage.py new_package_from_template $new_package_name$
```

Replace $new_package_name$ with a package name. **IMPORTANT:** Please avoid naming packages after built-in Python or Django components. In particular, this means you should avoid using names like django (which will conflict with Django itself), orange, or test (which conflicts with a built-in Python package).

This command creates a new package based on **package_template**. It generates new uids for template database objects, renames functions, renames files and registers the package in INSTALLED_APPS. (This command actually adds a line in your settings.py file).