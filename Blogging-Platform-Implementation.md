# About

This document describes the overall design and implementation of the features related to blogging. The documentation is structured as a sequence of features grouped by URI - moving from the front end user interaction to a rough sketch of the back end logic. It is not meant to be overly verbose but instead a light introduction to the feature set as it may be outdated soon due to rapid development.

Up to date as of `0.1.0`.

## Resource Map

Functional resources:

Index URI: `/blog`
Create URI: `/blog/new`
Item URI: `/blog/:blogId`

Incomplete resources:

Edit Blog URI: `/blog/edit/:blogId`
Manage Blogs URI: `/blog/manage`

## Blog Index

Covered resources:

* GET `/blog`

![Blog Index Page](http://i.imgur.com/T2DF8OZ.png)

The index page is meant to be the 'landing pad' for the blogging platform; the aggregate listing of blogs that a viewer would be able to peruse through. It is populated using a greedy `find()` - grabbing every blog document there is in the database and creating a series of three element rows.

## Blog Creation

Covered resources:

* GET `/blog/new`
* POST `/blog/new`

![New Blog Page](http://i.imgur.com/JixxnA0.png)

The front end for blogs includes two JavaScript libraries: [simplemde](https://github.com/NextStepWebs/simplemde-markdown-editor), an editor, and [showdown](https://github.com/showdownjs/showdown), a markdown parser. Simplemde is a complete package that includes spell checking, macro buttons, full screen editing, and preview functionality. The preview is handled by showdown as it will parse the written markdown and generate html to display.

When the form containing `simplemde`'s instantiation is submitted then a POST is received on the back end, storing both the `plaintextcontent` containing the markdown *and* generated HTML. The back end model code will also generate a caption and a normalized date for the index page.

## Blog Display

Covered resources:

* GET `/blog/:blogId`

![Blog Display Page](http://i.imgur.com/jfBTSsW.png)

The blog page has basic styling with the blog content centered in the middle of the page. The blog page itself is accessed by the blogs title and, on access, the `htmlcontent` field of the blog document is interpolated into a jade template.