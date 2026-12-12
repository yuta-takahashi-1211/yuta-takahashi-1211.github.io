source 'https://rubygems.org'

# Mirrors the GitHub Pages build image (actions/jekyll-build-pages v1.0.13:
# Ruby 3.3, github-pages 232), so local builds match the deployed site.
# github-pages brings jekyll, jekyll-feed, jekyll-sitemap, jekyll-redirect-from,
# jemoji, jekyll-remote-theme and jekyll-paginate.
group :jekyll_plugins do
  gem 'github-pages', '= 232'
  gem 'jekyll-include-cache', '= 0.2.1'
end

# Needed by `jekyll serve` on Ruby 3; also present in the Pages image.
gem 'webrick', '~> 1.8'
