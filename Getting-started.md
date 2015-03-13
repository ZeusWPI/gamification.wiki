1. Clone the project.
2. Run `bundle install` to install the gems.
3. [Generate a GitHub token](https://github.com/settings/tokens/new).
4. Replace `#dev#` in `github_token: #dev#` with your token in `config/secrets.yml` under `development`.
5. Update 'config/application.rb' to track some repositories.
5. Run `rake db:reset` to load the database scheme and fill it. This might take a while.
6. Run `bundle exec rails server` to start the server.