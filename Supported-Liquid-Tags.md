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


# Include other HTML Files

To include a file from the [`_includes`]() folder, simply use

    {% include <file> %}

To pass additional arguments, which can be used by the included file, add `key="value"`.
For example

    {% include asides/github.html username="Parallel-in-Time" %}

See [the Jekyll Documentation](http://jekyllrb.com/docs/templates/#tags) for details.
