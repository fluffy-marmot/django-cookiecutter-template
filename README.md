# Cookiecutter template for simple Django projects

Recently I wanted to start a new Django project but felt unenthusiastic about the repetitive task of adding the
boilerplate for a customized logger, sass support, and a few other simple things I usually like to use. I
created this [Cookiecutter](https://github.com/cookiecutter/cookiecutter) template to generate a new Django
project with a few odds and ends included.

## Usage
It is recommended to install [Cookiecutter](https://github.com/cookiecutter/cookiecutter) via pipx:
```bash
pipx install cookiecutter
```
### Generating project from template
Instead of using `django-admin` command to generate a new project as usual, you can generate a project from this
template, either using the repository directly as below, or forking the repository and editing the template to
suit your needs:
```bash
cookiecutter gh:fluffy-marmot/django-cookiecutter-template
```

### Installing dependencies

If using [uv](https://github.com/astral-sh/uv), you can simply make sure to use `"use_pyproject_toml": "yes"`
option when generating your project then, as usual:
```bash
uv sync
```
Alternatively, you can use `"use_requirements.txt": "yes"` option when generating your project then run the usual
commands to create a venv (or the ones appropriate for your OS):
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Template configuration

Ensure `"django_project_name"` given to cookiecutter is a valid Python identifier.

`"use_pyproject_toml"` - this determines whether a simple pyproject.toml should be generated. This should be set to
"yes" if you are going to use ruff. It mainly just contains ruff configuration and dependencies if using uv.

`"use_requirements_txt":` - generates a requirements.txt if desired

`"use_customized_logger"` - adds logging configuration based on the
[colorlog](https://github.com/borntyping/python-colorlog) package and adds this as a dependency. Also adds
logging to files in
`/logs/` directory using a rotating file handler. All the logging configuration is done via the LOGGING
dictionary in `settings.py` and can be easily customized.

![Logging preview](/readme_images/logging.png)

`"use_sass"` - adds support for sass using the
[django-sass-processor](https://github.com/jrief/django-sass-processor) package, which adds a few lines for configuration in settings.py. If you use the `"generate_example_simple_index_html": "yes"` cookiecutter option
when generating your project, it will also generate a few lines of .scss files to show usage.

`"use_precommit"` - generates a .pre-commit-config.yaml file if desired with a few simple precommit hooks for
fixing trailing whitespace and end of file fixer. Also adds a ruff precommit hook if the ruff config option is
selected.

`"use_ruff":` - add config for [ruff](https://github.com/astral-sh/ruff) to the pyproject.toml. Make sure to
generate the .toml file if selecting this option.

`"generate_example_simple_index_html"` - adds a basic index.html Django template, a view function in views.py,
and the `/` route configuration in urls.py file. If `"use_sass": "yes"` is used then also generates a simple .scss
example to clarify the file structure used.

