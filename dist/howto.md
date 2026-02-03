You can install the package locally in your existing venv in editable mode:

`.venv/bin/pip install -e .`
This installs it as a symlink so any code changes take effect immediately. Then run it with:

`.venv/bin/pythonwarrior`
Alternatively, if you just want to build a distributable package:


`.venv/bin/pip install build`
`.venv/bin/python -m build`
This creates .tar.gz and .whl files in a dist/ directory that you can install elsewhere with 
`pip install dist/pythonwarrior-0.0.8-py3-none-any.whl.`