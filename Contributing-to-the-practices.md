Though the "practices" are not numbered on the site, however, they are organized sequentially. The files are numbered 1-10 like this: `01-title-of-step.md`. The numbering is important, because this is how we determine the order in which they are displayed on the web.

## To edit an existing practice: 

1. [Visit the `_practices` folder](https://github.com/bcgov/digital-toolkit/tree/master/_practices).
1. Click the step that you would like to edit, then select the pencil icon (top-right)
1. The repository will be automatically forked to your repository and you will be able to edit the file.
1. When you are finished making all of your edits to the file, click the green "commit" button at the bottom of the page. There will be a place to provide a description of your change; this is to describe to the site steward, the nature of the change, and helps expedite the process.
1. Now, on your forked repository's homepage, click "Pull Request".
1. Follow the instructions giving reasons for your changes, then click submit in order to submit your request.

## Practices Front Matter

The Practices accept two values for front matter: `title` and an optional `glyphicon` value. The `title` value is used to display the practice on the homepage while the optional `glyphicon` value is used to display the icon next to the title of the practice. 

### Adding an icon next to the title on the homepage

All possible icons are listed here: <https://getbootstrap.com/docs/3.3/components/> Simply copy the name of the icon you would like to use. For example: `glyphicon-asterisk` 

Note that `glyphicon glyphicon-asterisk` is incorrect while `glyphicon-asterisk` _is_ correct (in other words, we do not copy the word "glyphicon" but we do copy the term "glyphicon-`<nameOfIcon>`". This becomes the icon name inside our website. Paste the icon name into the `glyphicon` front matter value, like this:

```
---
title: Put your user and their needs at the centre of your design
glyphicon: glyphicon-resize-small
---
```