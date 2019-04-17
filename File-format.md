The page-object data is stored in JSON. The following is a description of the structure.

* version: 1 (version of the file format)
* pages (list of page objects in the file)
  * title (title of the page when created, user may use as human-friendly page id)
  * uid (machine-friendly unique identifier)
  * url (optional, URL of the page when added)
  * matchers (optional, can be evaluated to determine if the current browser page is this page)
    * type (how this matcher is applied, such as url_regex, or title_match)
    * value (the RegEx pattern or text to match)
  * elements (list of elements on the page)
    * name (human-friendly page id)
    * uid (machine-friendly unique identifier)
    * tag (optional, HTML tag type, e.g. h1, a, img)
    * locators (list of locators that can be used to find this element on the page
      * type (the location method)
      * data (used by the locator of specific types)

# Example

```
{
    "version": 1,
    "pages": [
        {
            "name": "Page number 1",
            "uid": 123123123,
            "url": "https://github.com/ChrisLMerrill/PageObjectsBuilder/wiki/File-format",
            "matchers": [
                {"type":"title_match","value":"File format * ChrisLMerrill/PageObjectsBuilder Wiki"}
            ],
            "elements": [
                {
                    "name":"Edit button",
                    "uid": 456456465,
                    "tag":"input",
                    "locators": [
                        {"type":"css", "data":".edit.button"},
                        {"type":"xpath", "data":"(//input)[3]"}
                    ]
                }
            ]
        }
    ]
}
```