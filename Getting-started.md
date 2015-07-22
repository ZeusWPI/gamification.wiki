1. Clone the project.
2. Install `mysql` or `mariadb` locally and make sure the MySQL daemon is running.
3. Run `bin/setup_db.sh` to create necessary databases
4. Run `bundle install` to install the gems.
5. [Generate a GitHub token](https://github.com/settings/tokens/new).
6. Replace `#dev#` in `github_token: #dev#` with your token in `config/secrets.yml` under `development`.
7. Update `config.repositories = ...` in `config/application.rb` to track some repositories.
8. Run `bundle exec rspec` and make sure all tests succeed
9. Run `rake db:reset` to load the database scheme and fill it. This might take a while.
10. Run `bundle exec rails server` to start the server.