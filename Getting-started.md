1. Clone the project.
2. Run `bundle install` to install the gems.
3. Run `rake secret` in the newly created directory to generate a secret.
4. Create a file `config/initializers/secret_token.rb` with the following content.
   * `Gamification::Application.config.secret_key_base = 'your_generated_secret_from_step_two'`
5. Run `rake db:reset` to load the database scheme and fill it. This might take a while.
6. Run `rails server` to start the server.