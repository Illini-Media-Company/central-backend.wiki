# Form
### Description
The form macros are used to create any form used in the IMC Console. Form elements can be used standalone, or grouped together as a form with a submission button.

### Relevant Files
* `/templates/macros/form.html`
* `/static/macros/form.css`

### Usage
To use the macro in an html file, it is necessary to put `{% import "macros/form.html" as form %}` at the top of the file, outside of any other Jinja block. To ensure proper styling, it is necessary to put `<link rel="stylesheet" href="/static/macros/form.css">` inside of an `extra_head` block.

# Pagination