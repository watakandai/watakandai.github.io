# watakandai.github.io

Personal site for Kandai Watanabe, built with [Jekyll](https://jekyllrb.com/)
and the [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) theme.

**Live at <https://watakandai.github.io>.** GitHub builds and publishes the site
itself on every push to `master` (the classic "Pages" build — there is no
Actions workflow). You do not need to build or commit anything under `_site/`.

## Running the site locally

You need a Ruby that GitHub Pages supports. Ruby 4.x is too new for the current
Pages gem set, and macOS's built-in Ruby is too old, so install Ruby 3.4:

```bash
brew install ruby@3.4
```

It is keg-only, meaning it will not replace your system Ruby. Put it first on
`PATH` for this project only:

```bash
export PATH="/opt/homebrew/opt/ruby@3.4/bin:$PATH"
```

Then, from the repository root:

```bash
bundle install
```

```bash
bundle exec jekyll serve
```

The site is served at <http://localhost:4000> and rebuilds as you edit. Stop it
with `Ctrl-C`.

> If Jekyll fails with `Invalid US-ASCII character`, your shell has no UTF-8
> locale set. Run `export LANG=en_US.UTF-8` and try again.

You can ignore the `DEPRECATION WARNING: Passing a string to call()` lines — they
come from the theme's bundled Susy stylesheets and do not affect the output.

## Editing content

| What | Where |
| --- | --- |
| Standalone pages (About, Code, LooKey, …) | `_pages/` |
| Blog posts | `_posts/` |
| Research entries | `_research/` |
| Top navigation | `_data/navigation.yml` |
| Site-wide settings | `_config.yml` |
| Images | `images/` |
| Stylesheets | `assets/_scss/`, entry point `assets/css/main.scss` |

Stylesheets are compiled by Jekyll itself — there is no separate CSS build step.

## Updating dependencies

Two dependency sets, updated separately.

**Ruby gems.** The site is built by GitHub's Pages builder, which uses its own
pinned set of gems. The `github-pages` gem in the `Gemfile` mirrors that set
exactly, so keeping it current is how the site picks up Jekyll, Nokogiri and
kramdown security fixes. Check <https://pages.github.com/versions/> for the
version GitHub is running, bump the pin in the `Gemfile`, then:

```bash
bundle update
```

Commit the updated `Gemfile.lock`.

**JavaScript.** `assets/js/main.min.js` is the single bundle the site serves. It
is built from jQuery and a few plugins (installed from npm) plus the small
scripts in `assets/js/`. To refresh them:

```bash
npm update && npm run build:js
```

Commit both `package-lock.json` and the rebuilt `assets/js/main.min.js` — the
bundle is served directly, so a change to it only takes effect once committed.

Stay on the jQuery 3.x line: jQuery 4 removes `.bind()` and `.delegate()`, which
the bundled Smooth Scroll plugin still uses.

Check both for known vulnerabilities with:

```bash
npm audit
```

## Credits

Theme: [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes) by
Michael Rose. Also uses [Susy](https://www.oddbird.net/susy/),
[Breakpoint](http://breakpoint-sass.com/),
[Font Awesome](https://fontawesome.com/),
[Magnific Popup](https://dimsemenov.com/plugins/magnific-popup/),
[FitVids.JS](http://fitvidsjs.com/),
[jQuery Smooth Scroll](https://github.com/kswedberg/jquery-smooth-scroll),
[Stickyfill](https://github.com/wilddeer/stickyfill), and Greedy Navigation by
[lukejacksonn](https://codepen.io/lukejacksonn/pen/PwmwWV).

## License

The MIT License (MIT)

Copyright (c) 2016 Michael Rose

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
