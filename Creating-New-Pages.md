## General Marks

### Special YAML Entries

If you don't need one of the given YAML field, leave it empty or remove it.


#### `subnavbar`
Most pages have a `subnavbar` entry in their YAML header.
This field is used as an identifier in the dropdown subnavigation.
You will want to give a short unique identifier here.

#### `date` and `update`

The `date` of a page is the datetime of its first creation and `update` should be set and updated to the current datetime whenever updates are made to that page.
A datetime is always of the form:

    YYYY.MM.DD HH:MM:SS +ZZZZ

where `+ZZZZ` is the time zone in `HHMM` notation relative to UTC.
For DST in Europe/Berlin, this would be `+0200` and for DST in Los Angeles `-0700`.

#### `footer`

A boolean value to specify, whether the date or update time should be visible at the end of the page.

#### `short_desc`

Some pages can have a `short_desc` field.
The text entered here will show up on the overview pages, e.g. for projects or groups.


## Code Page

Code pages, those which show up in `parallel-in-time.github.io/codes/`, reside in the [`_codes`][code_dir] folder.
To add a new code, copy the [`code template`][code_template] into this folder, rename it to be a `.markdown` file and fill it with your content accordingly.
It will automatically/-magically show up on the [codes index page][code_index] and as a link in the navigation drop down.

The `developers` YAML field is a list of developers, which will show up in the sidebar.
Each developer has a `name`, `email` and optional boolean flag to indicate, whether he or she is a lead developer of that code.

The `github_repo` YAML field must be of the form `<username>/<repo>` as given by [GitHub](github.com).

[code_dir]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/tree/source/_codes
[code_template]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/blob/source/_templates/code_page
[code_index]: http://parallel-in-time.github.io/codes/index.html


### Event Page

See [[Creating Events]].


## Group Page

Group pages, those which show up in `parallel-in-time.github.io/groups/`, reside in the [`_groups`][group_dir] folder.
To add a new group, copy the [`group template`][group_template] into this folder, rename it to be a `.markdown` file and fill it with your content accordingly.
It will automatically/-magically show up on the [groups index page][group_index] and as a link in the navigation drop down.

The `members` YAML field is a list of the group members, which will show up in the sidebar.
Each member has a `name`, `email` and optional boolean flag to indicate, whether he or she is the corresponding member, i.e. group head.

[group_dir]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/tree/source/_groups
[group_template]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/blob/source/_templates/group_page
[group_index]: http://parallel-in-time.github.io/groups/index.html


## Method Page

Method pages, those which show up in `parallel-in-time.github.io/methods/`, reside in the [`_methods`][method_dir] folder.
To add a new method, copy the [`method template`][method_template] into this folder, rename to be a `.markdown` file and fill it with your content accordingly.
It will automatically/-magically show up on the [methods index page][method_index] and as a link in the navigation drop down.

[method_dir]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/tree/source/_methods
[method_template]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/blob/source/_templates/method_page
[method_index]: http://parallel-in-time.github.io/methods/index.html


## Project Page

Project pages, those which show up in `parallel-in-time.github.io/projects/`, reside in the [`_projects`][project_dir] folder.
To add a new project, copy the [`project template`][project_template] into this folder, rename to be a `.markdown` file and fill it with your content accordingly.
It will automatically/-magically show up on the [projects index page][project_index] and as a link in the navigation drop down.

[project_dir]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/tree/source/_projects
[project_template]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/blob/source/_templates/project_page
[project_index]: http://parallel-in-time.github.io/projects/index.html
