## Relevant files:
* `/util/changelog_parser.py`
* `/templates/changelog.html`
* `main.py`
* `CHANGELOG.md`

## Functionality
The changelog page displays all information from CHANGELOG.md. The top of the page displays the most recent release, and sections below show older releases. 

`main.py` defines a Flask route for the page, located at URL path `/changelog`. `util/changelog_parser.py` Gets the markdown text from `CHANGELOG.md` and parses it into individual versions. The content of each version — which includes all the text below the version number listing specific features, fixes, etc. — is turned into HTML content that can be rendered. The `changelog()` function in `main.py` calls the function in `util/changelog_parser` and separates the most recent release from older releases. These are passed into `/templates/changelog.html` for rendering.