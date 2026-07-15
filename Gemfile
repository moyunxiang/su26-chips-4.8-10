source "https://rubygems.org"

ruby "3.3.8"

gem "rails", "7.1.5"
gem "sprockets-rails"
gem "puma", ">= 5.0"
gem "importmap-rails"
gem "tzinfo-data", platforms: %i[ windows jruby ]
gem "bootsnap", require: false

group :development, :test do
  gem "sqlite3", ">= 1.4"
  gem "debug", platforms: %i[ mri windows ]
end

group :development do
  gem "web-console"
end

group :production do
  gem "pg"
end
