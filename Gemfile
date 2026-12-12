source 'https://rubygems.org'

group :jekyll_plugins do
  gem 'jekyll'
  gem 'jekyll-feed'
  gem 'jekyll-sitemap'
  gem 'jekyll-redirect-from'
  gem 'jemoji'
  gem 'webrick', '~> 1.8'
end

gem 'github-pages'
# Pinned for the local Docker setup only. The GitHub Pages build image
# (actions/jekyll-build-pages) ships its own connection_pool, and this pin
# made it skip the Gemfile with a warning.
gem 'connection_pool', '2.5.0' unless ENV['GITHUB_PAGES']
