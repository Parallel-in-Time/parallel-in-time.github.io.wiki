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


## News Post

Copy the [`news post template`][news_post_template] into the [`_posts`][news_dir] folder, rename it to be a `.markdown` file while complying with the [naming convention][naming_convention] and fill in its content appropriately.

The YAML field `categories` is either empty or a list of keywords for this news entry.
They will show up at the end of the news post and link to other news entries with the same category.

Within the content of the news post, you can use one separator `<!--more-->` to indicate the end of the teaser.
Usually, the teaser is the first paragraph and should end with this separator.
On the [news index][news_index] page only the teaser will be shown and the whole news post if no separator has been used.

[news_dir]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/tree/source/_posts
[news_post_template]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/blob/source/_templates/news_post
[news_index]: http://parallel-in-time.github.io/news/index.html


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


## Event Page

The events are split up into two groups: **upcoming** and **past**.

### Creating a New Event (_past_ or _upcoming_)

To add a new event (_upcoming_ or _past_), copy the appropriate template ([`event past template`][event_past_template] or [`event past template`][event_past_template]) into the corresponding folder ([`_events_past`][event_past_dir] or [`_events_upcoming`][event_upcoming_dir]), rename it to be a `.markdown` file while complying with the [naming convention][naming_convention] and fill it with your content accordingly.
It will automatically/-magically show up on the [events index page][event_index] and as a link in the navigation drop down.

### Moving an Event from `upcoming` to `past`

Just move the `.markdown` file from [`_events_upcoming`][event_upcoming_dir] to [`_events_past`][event_past_dir] and change the `subnavbar` YAML field in it from `Upcoming` to `Past` as well as in the field `permalink` replace `upcoming` by `past`.  
That's it.

[event_past_template]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/blob/source/_templates/event_past_page
[event_upcoming_template]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/blob/source/_templates/event_upcoming_page
[event_past_dir]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/tree/source/_events_past
[event_upcoming_dir]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/tree/source/_events_upcoming
[event_index]: http://parallel-in-time.github.io/events/index.html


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


[naming_convention]: https://github.com/Parallel-in-Time/parallel-in-time.github.io/wiki#events-past-and-upcoming-and-news