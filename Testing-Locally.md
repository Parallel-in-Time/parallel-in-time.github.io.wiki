## Preparations

You will need [Ruby](ruby-lang.org).
We recommend using [RVM](rvm.io) for setting up and managing the Ruby environment for this site.

1. install [RVM](rvm.io)
2. install Ruby 1.9.3

        rvm install 1.9.3
3. prepare an environment (called _gemset_)

        rvm use 1.9.3
        rvm gemset create pintorg
        rvm use 1.9.3@pintorg
3. in the root of this repository on the `source` branch run

        bundle install


## Testing Locally

First activate your local Ruby environment with `rvm use 1.9.3@pintorg`.
Then you can simply run `octopress serve --watch` and it will build the site, serve it at [localhost:4000](http://localhost:4000) and update whenever you change some files for immediate inspection in your favorite browser.