source "https://rubygems.org"

# Bundle edge Rails instead: gem "rails", github: "rails/rails", branch: "main"
gem "rails", "~> 8.1.3"
# The modern asset pipeline for Rails [https://github.com/rails/propshaft]
gem "propshaft"
# Use sqlite3 as the database for Active Record
gem "sqlite3", ">= 2.1"
# Use the Puma web server [https://github.com/puma/puma]
gem "puma", ">= 5.0"
# Use JavaScript with ESM import maps [https://github.com/rails/importmap-rails]
gem "importmap-rails"
# Hotwire's SPA-like page accelerator [https://turbo.hotwired.dev]
gem "turbo-rails"
# Hotwire's modest JavaScript framework [https://stimulus.hotwired.dev]
gem "stimulus-rails"
# Build JSON APIs with ease [https://github.com/rails/jbuilder]
gem "jbuilder"
# Use Active Model has_secure_password [https://guides.rubyonrails.org/active_model_basics.html#securepassword]
gem "bcrypt", "~> 3.1.22"
# Tailwind CSS for styling
gem "tailwindcss-rails"
# Hyperliquid SDK
gem "hyperliquid"
# Ethereum JSON-RPC client for on-chain reads (uncollected fee queries)
gem "eth"
# eth requires rbsecp256k1, whose last release (6.0.0) pins rubyzip ~> 2.3 and
# cannot take the fix for CVE-2026-85396 (rubyzip >= 3.4). Upstream is
# unmaintained, so pin a fork that allows rubyzip >= 3.4 and bundles
# libsecp256k1 v0.8.0 (upstream 6.0.0 bundles v0.2.0). Remove this pin once
# an upstream rbsecp256k1 release allows rubyzip >= 3.4.
gem "rbsecp256k1", github: "carter2099/rbsecp256k1", ref: "bbfe3e346828e39d13aa590cca7cc74f663d2fde"
gem "nokogiri", ">= 1.19.1"
gem "rack", ">= 3.2.5"
# rdoc 8 no longer depends on psych, so without this the app would load Ruby's
# default psych (5.2.x), which is affected by GHSA-cc8r-2g8f-7gh9,
# GHSA-g66p-mmhj-j648 and GHSA-jq8v-72r3-49jr.
gem "psych", ">= 5.5.4"

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem "tzinfo-data", platforms: %i[ windows jruby ]

# Use the database-backed adapters for Rails.cache, Active Job, and Action Cable
gem "solid_cache"
gem "solid_queue"
gem "mission_control-jobs"
gem "solid_cable"

# Reduces boot times through caching; required in config/boot.rb
gem "bootsnap", require: false

# Deploy this application anywhere as a Docker container [https://kamal-deploy.org]
gem "kamal", require: false

# Add HTTP asset caching/compression and X-Sendfile acceleration to Puma [https://github.com/basecamp/thruster/]
gem "thruster", require: false

# Use Active Storage variants [https://guides.rubyonrails.org/active_storage_overview.html#transforming-images]
gem "image_processing", "~> 2.0"
# Keep the gem installed (docker build needs it for ImageProcessing::Vips) but
# don't auto-require at boot: ruby-vips loads libvips via FFI, which is absent
# on the homelab host. Explicit `require "vips"` paths still work.
gem "ruby-vips", "~> 2.0", require: false

group :development, :test do
  gem "dotenv-rails"

  # See https://guides.rubyonrails.org/debugging_rails_applications.html#debugging-with-the-debug-gem
  gem "debug", platforms: %i[ mri windows ], require: "debug/prelude"

  # Audits gems for known security defects (use config/bundler-audit.yml to ignore issues)
  gem "bundler-audit", require: false

  # Static analysis for security vulnerabilities [https://brakemanscanner.org/]
  gem "brakeman", require: false

  # Omakase Ruby styling [https://github.com/rails/rubocop-rails-omakase/]
  gem "rubocop-rails-omakase", require: false
end

group :development do
  # Use console on exceptions pages [https://github.com/rails/web-console]
  gem "web-console"

  # YARD documentation generator [https://yardoc.org]
  gem "yard", require: false
end

group :test do
  # Use system testing [https://guides.rubyonrails.org/testing.html#system-testing]
  gem "capybara"
  gem "selenium-webdriver"
  gem "webmock"
  gem "minitest-mock"
end
