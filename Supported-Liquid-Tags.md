# MathJAX

To render mathematical formulas a [Liquid Tag for MathJAX](https://gist.github.com/jessykate/834610) is available. Use it with

    {% m %}a+b=c{% em %}

for inline formula and

    {% math %}
    a+b=c
    {% endmath %}

for block-formula.
Everything supported by [MathJAX](http://www.mathjax.org/) is possible.


# Code Highlighting

Syntax highlighting of source code snippets is supported via Jekyll's `highlight` tag:

    {% highlight <lang> %}
    beautiful source code
    {% endhighlight %}

where `<lang>` is one of the [languages supported by Pygments](http://pygments.org/docs/lexers/) (use the `Short names` identifier). Further details on that in [Jekyll's Documentation](http://jekyllrb.com/docs/templates/#code-snippet-highlighting).


# Cross-Referencing other Posts/Pages

For cross-linking other posts and pages on this site, use the `post_url` tag:

    {% post_url [<subdir>/]<post> %}

[Details here](http://jekyllrb.com/docs/templates/#post-url).


# Cite and List Publications

Any publications listed in the main _BibTeX_ file in `_bibliography/pint.bib` can be used for citation on all pages and posts.

    {% cite <IDENTIFIER> %}

e.g. `{% cite Nievergelt1964 %}`.
The _BibTeX_ identifier is also shown on the rendered HTML page in the grey box right of an entry.

To list all cited publications at the end of the page, add

    {% bibliography --cited %}


# Include other HTML Files

To include a file from the [`_includes`]() folder, simply use

    {% include <file> %}

To pass additional arguments, which can be used by the included file, add `key="value"`.
For example

    {% include asides/github.html username="Parallel-in-Time" %}

See [the Jekyll Documentation](http://jekyllrb.com/docs/templates/#tags) for details.
