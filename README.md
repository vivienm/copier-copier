# Copier project template

A [Copier](https://copier.readthedocs.io/en/stable/) template for Copier templates!

## Quickstart

First, [install Copier 9.19.1 or later](https://copier.readthedocs.io/en/stable/#installation).

Then, to create a new project based on this template, run the following command and fill in the form:

```bash
copier copy 'https://github.com/vivienm/copier-copier' path/to/your/project
```

To enable updates, initialize a Git repository in the generated project and commit its files, including `.copier-answers.yml`.

Before updating, enter the generated project's directory and make sure its working tree is clean.

Later, to update your project as this template evolves, run:

```bash
copier update --skip-answered
```

## Project layout

This template uses itself, so it's a bit messy. Here is a quick overview:

* The nested directory `template/template` contains common template files for all final projects, regardless of the language.
  As such, it is relatively empty.
* The top-level directory `template` contains common template files for Copier template projects.
  It is based on the templates in the `template/template` directory.
* Finally, the root directory `.` (i.e., this project itself) is based on the templates in the `template` directory.
  Its `copier-overrides.yml` adds the `copier-` prefix to suggested GitHub repository names.

Consequently, all Jinja-like filenames in the `template/template` directory should be quoted with `{{ '{{' }} ... {{ '}}' }}` to prevent Copier from rendering them prematurely when processing the `template` directory.

Edit the shared Quickstart in `template/README.md.jinja`, then use Copier to propagate it to this README.

To update the project:

```bash
# First, make some changes in the nested common template directory.
vim template/template/some_file
git add -- template/template/some_file
git diff --cached
git commit -m "chore: update some file"
git push

# Then, propagate the change to the top-level copier template directory.
copier update --skip-answered
# Resolve any conflicts before staging. Review the staged changes.
git add --all
git diff --cached
git diff --cached --check \
  && git commit -m "chore: propagate $(git rev-parse --short HEAD) to copier template" \
  && git push

# Finally, propagate the change to the project itself.
copier update --skip-answered
# Resolve any conflicts before staging. Review the staged changes.
git add --all
git diff --cached
git diff --cached --check \
  && git commit -m "chore: propagate $(git rev-parse --short HEAD) to project" \
  && git push
```
