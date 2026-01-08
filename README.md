# Book Twins Jinja Template

This project contains a Jinja template for the "My Book Twins" page based on the Figma design.

## Files Included

- `index.j2` - The main Jinja template file
- `context.json` - Example JSON data with sample values
- `styles.css` - Custom CSS styles for the page
- `README.md` - This file

## Requirements

- Python 3.7+
- pipx (for running jinja-cli without installation)

## Usage

### Render the template using jinja-cli:

```bash
pipx run jinja-cli -d context.json index.j2 > index.html
```

This will generate an `index.html` file that you can open in your browser.

### Alternative: Install jinja-cli locally

If you prefer to install jinja-cli locally:

```bash
pip install jinja-cli
jinja-cli -d context.json index.j2 > index.html
```
