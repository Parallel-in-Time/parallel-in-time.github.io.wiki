## A little guide on how to get your awesome content onto parallel-in-time.github.io

### General Workflow

1.  [fork the repository](https://github.com/Parallel-in-Time/parallel-in-time.github.io/fork)
2. clone your fork
3. checkout the `source` branch
4. create a feature branch `my-awesome-new-content` or `fix-anoying-typo`
5. read [[Creating New Pages]]
6. add or edit your awesome content or fix a typo you found
7. add and commit your changes
8. create a pull request (PR) against the [`source` branch](https://github.com/Parallel-in-Time/parallel-in-time.github.io/tree/source)
9. wait for one of the admins to merge your PR and see your content online

### Where to Add Content

With the exception of a few files, all content is written with [Markdown](http://daringfireball.net/projects/markdown/) syntax and a couple of [Liquid Tags](jekyllrb.com/docs/templates/index.html). For a list of supported tags see [[Supported Liquid Tags]].

The site is ordered into a few general topics: **Events**, **Groups**, **Projects**, **Codes** and **News**.

Each of these topics has an own directory where to put new content and certain templates:

| Topic    | Directory                               | Template       | Remark                            |
|----------|-----------------------------------------|----------------|-----------------------------------|
| Codes    | [`_codes`][codes]                       | `code_age`     |                                   |
| Events   | [`_events_past`][events_past]           | `event_page`   | for up past events                |
|          | [`_events_upcomming`][events_upcomming] | `event_page`   | announcements of upcomming events |
| Groups   | [`_groups`][groups]                     | `group_page`   |                                   |
| Methods  | [`_methods`][methods]                   | `method_page`  |                                   |
| News     | [`_posts`][posts]                       | `news_post`    |                                   |
| Projects | [`_projects`][projects]                 | `project_page` |                                   |

Read about the short and few details on [[Creating New Pages]].

[codes]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/tree/source/_codes
[events_past]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/tree/source/_events_past
[events_upcomming]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/tree/source/_events_upcomming
[groups]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/tree/source/_groups
[methods]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/tree/source/_methods
[posts]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/tree/source/_posts
[projects]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/tree/source/_projects

### Required Naming Conventions

There are some expected conventions for file names enforced by the conversion and build system (in our case [Jekyll](http://jekyllrb.com/) and [Octopress](https://github.com/octopress/octopress)).


### Structure of Content Files

All content files (those, which are of type `text/plain` and have the `.markdown` ending) have a [YAML](http://yaml.org/)-formatted header enclosed in two lines of three dashes.  
This header provides all the basic meta information for the specific content, such as *Title*, *Author*, *Creation Date*, *Date of Last Update*, *Template*, *Categories*, etc.

The actual Markdown-formatted content follows after the header.


### Testing the Site Locally

See [[Testing Locally]].
