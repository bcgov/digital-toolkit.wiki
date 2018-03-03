The guides can be edited on GitHub by [visiting the `_guides` folder](https://github.com/bcgov/innovation-toolkit/tree/master/_guides) and finding and clicking on the guide markdown file that you'd like to edit.

## Editing an Existing Guide

### Editing guide front-matter and metadata

Once you are editing a guide file, be sure to pay close attention the the "[front matter](https://jekyllrb.com/docs/frontmatter/)" at the top of the file. The front-matter is surrounded by two rows or "fences" of three hyphens, like this:

```
---
title: Approaches to Collaborating/Contributing
guide: BC Policy Framework for GitHub
subsection: Employee Guide
last-edit: February 20, 2018
---
```

The values of: `title`, `guide`, `subsection`, and `last-edit` are special. We use the `guide` value in order to determine which guide this file belongs to (in this case the guide belongs to the "BC Policy Framework for GitHub" guide).

In the example above, if you wanted to change the title of the guide you would edit the value on the right side of the `title:` keyword.

Be sure to update the `last-edit` value to the date that you edited the guide. This helps other users of the guides understand how old or dated the information is.

### Editing guide content

After you have edited the guide's front-matter, you can proceed to edit the guide's content. A small knowledge of the [Markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) markup language is required in order to make the edits. In general, it is very easy to use. Markdown allows for easy editing of HTML, without knowing the full HTML specification.

Finish making your edits to the guide(s) on your fork of the website and then submit your [pull request](https://help.github.com/articles/creating-a-pull-request/) on GitHub.

## The `introduction.md` file

Each guide must have an `introduction.md` file inside the guide's folder. This is the main file for a specific guide. We use its content on the landing page of a given guide. You are free to edit this file also, however, please note that **the front-matter "`guide`" and "`title`" must be exactly the same**. For example, when editing [the Agile guide](https://github.com/bcgov/innovation-toolkit/tree/master/_guides/agile) the front matter in the `introduction.md` file would look like this:

```
---
title: Agile Scrum
guide: Agile Scrum
---
```

Notice that the `title` and `guide` values are both exactly the same (in this case "Agile Scrum").

## Adding an entirely new guide

1.  [Visit the `_guides` folder](https://github.com/bcgov/innovation-toolkit/tree/master/_guides)
1.  Click the "Create new file" button
1.  At the top of your new file, you will see the path to the new file, like this: `innovation-toolkit/_guides/<blank>`
1.  Enter your new guide name, followed by a forward slash and then "introduction.md" Example: `innovation-toolkit/_guides/my-new-guid-name/introduction.md` (Replace "my-new-guide-name" with the actual name of your new guide).
1.  This will create a new folder called "my-new-guide-name" and an `introduction.md` file inside that folder.
1.  Add the front matter:

```jekyll
---
title: My New Guide Name
guide: My New Guide Name
---
```

Note that the `title` and `guide` values are exactly the same.

Add content (in the form of markdown) to the `introduction.md` file. This content will show on the main page of the guide.

You are now ready to add more pages to your guide.

1.  Create another file using the same method outlined above for the `introduction.md` file. You may call the new file whatever you like but do not use capitals and replace spaces with a hyphen ("-").
1.  Add front matter to the new guide file like before, but this time replace the `title` value with the title of that section of the new guide. Leave the `guide` value the same as the `introduction.md` file:

````markdown
```jekyll
---
title: My Awesome Title
guide: My New Guide Name
---
```
````

Congrats! You have just created your first guide! Add more pages/sections to your guide by adding more files, following the process above.
