# Goals

Allows the user to quickly create and edit a data model that describes a group of pages in an application by interacting with the pages and elements in the browser.

The result is a PageObjects file may then be used by test automation software as a dictionary of PageObjects information or translated into a suitable form for that purpose.

# Main Features

1. Create and edit a PageObjects file
2. Add the current page to the file
3. Select an element to add to the file
4. Select locator(s) for the element, from a list of suggestions
5. Load existing file (or use most recent from browser storage?)
6. Save (download) edited file

# File format

See [File-format](https://github.com/ChrisLMerrill/PageObjectsBuilder/wiki/File-format) page.

# PageObject attributes

* **library version** - The version of the library that created this file.
* **version** - The version of the Page Object
* **id** - a unique identifier for the page that can be used in code
* **name** - human-friendly identifier for the page
* **matchers** - a list of matching patterns used to identify the page, which allows the extension to determine which page the browser is currently on
* **elements** - a list of elements on the pages (see element attributes)

## Element attributes

* **id** - an identifier for the element that can be used in code (unique within the page)
* **type** - tag type such as span, table, button, etc
* **name** - human-friendly identifier for the element
* **locators** - a list of locators for finding the element on the page (in descending order of precedence)

