The page-object data is stored in JSON. The following is a description of the structure.

* version: 1 (version of the file format)
* pages (array of page objects in the file)
** title (title of the page when created, user may use as human-friendly page id)
** uid (machine-friendly unique identifier)
** url (optional, URL of the page when added)
** url_regex (optional, regex that identifies this page based on a URL)
** elements (array of elements on the page)