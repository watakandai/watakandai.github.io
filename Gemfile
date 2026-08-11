source "https://rubygems.org"

# GitHub Pages builds this site with its own pinned set of gems (the "legacy"
# Pages builder, i.e. no Actions workflow). The `github-pages` gem mirrors that
# set exactly, so keeping it current is how this site gets Jekyll/nokogiri/
# kramdown security updates. Bump the pin below when GitHub ships a new
# version: https://pages.github.com/versions/
gem "github-pages", "~> 232", group: :jekyll_plugins

# Not part of the Ruby stdlib since Ruby 3.0, but `jekyll serve` needs it.
gem "webrick", "~> 1.9"
