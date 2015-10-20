Federalist will show a file listing for any repository/project that is added to it. By default, this listing is all of the files in the project, and enables the user to browser through them. However, as part of our effort to break away from `git` paradigms for content editors, we want to lay out the file listing in a more usable way. Instead of showing "files", we want to show the user only the "pages" they should be thinking about with regards to editing content.

Federalist looks for a `_navigation.json` file in the root of a project to denote what "files" are "pages" that the user needs to care about. This file can be generated in any form, though for Jekyll sites it is likely best if `_navigation.json` is generated dynamically after each build, to make sure it stays current and up to date.

The schema for `_navigation.json` is simple.

Each "page" must have:

1. A `title` value, which should be a string. This will be the title shown to the user of the page in the listing
2. A `href` value, which should point to the respective "file". This link will be displayed as "Edit" in Federalist and should link the user to the proper file, loaded into the editor. The value should not begin with a "/" and should be a relative URL from the root of the project structure (not the generated output).

A "page" may have the following:

1. A `children` value, which should be an array of pages. This explains hierarchy to Federalist so that pages can be shown under their conceptual parents.

Here is an example of a small `_navigation.json`:

```
[
  {
    "title": "About",
    "permalink": "/about/",
    "href": "pages/about.md"
  },
  {
    "title": "Approach",
    "permalink": "/approach/",
    "href": "pages/approach.md"
  },
  {
    "title": "Work",
    "permalink": "/work/",
    "href": "pages/work.md",
    "children": [
      {
        "title": "Project 1",
        "permalink": "/work/",
        "href": "pages/projects/microloans-for-farmers.md"
      },
      {
        "title": "Project 2",
        "permalink": "/work/",
        "href": "pages/projects/reducing-summer-melt.md"
      }
    ]
  }
]
```