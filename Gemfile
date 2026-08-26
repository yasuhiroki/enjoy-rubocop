source "https://rubygems.org"

submodule_path = "vendor/gems/rubocop-submodule"
if File.exist?("#{submodule_path}/rubocop-submodule.gemspec")
  gem "rubocop-submodule", path: submodule_path
else
  gem "rubocop-submodule", git: "https://github.com/yasuhiroki/rubocop-submodule.git"
end

gem 'faraday', '~> 2'
