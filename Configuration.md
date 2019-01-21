**Everybody in this class should be able to setup a basic rails app.**

Even though the team project starts this week, you all ought to take the first day in order to follow the readme up to the end. Take your time and read about every step of the process. Remember our philosophy: don't go too deep, strengthen your knowledge. For example, if you aren't very familiar with the `rails new` command, just take a look at the rails guide in order to have a better idea about the different options that this command offers. If on the other hand you are very comfortable with this command, just take a look at the middelware section of the rails guide in order to go further.

Feel free to explore different options from the ones provided here, however it is highly recommended that you follow this specific setup for your team projects. Remember, we will not be spending time debugging configurations that strayed from the given instructions.

**At the end of the day, choose the repository that you will be using for your team projects.**

* Init command : rails new ECommerce --database=postgresql --skip-test --skip-bundle  

* Init Gemfile :  
  * gem versions  
  * ruby version - read from file  
  * alphabetical order (rubocop)  

* New Gems :  

  * 'figaro' (environment variables management)  
   
  * 'bootstrap' (css/js)  
   
  * 'rspec-rails' (test framework)  
  * 'factory_bot_rails' (testing helpers for models)  
  * 'shoulda-matchers' (testing helpers for models)  
  * 'database_cleaner' (testing helpers for the database)  
  * 'faker' (generate random data for test models)  
  * 'simplecov' (test coverage data)  
   
  * 'rubocop' (linting and good practice)  
  * 'rubocop-rspec'  
  * 'sandi_meter' (clean code)  
   
  * 'annotate' (models annotation)  
  * 'husky' (git hooks)  

* Init gemset :  
  * run `echo "THP-Next-e-commerce" >> .ruby-gemset`  
  * leave directory  
  * run `bundle install`  

* Rubocop :  
  * create rubocop configuration file : .rubocop.yml
  * run `rubocop -a` in order to eliminate the offense : **frozen_string_literal: true**

* Rspec :  
  * run `rails generate rspec:install`
  * add **spec/examples.txt** in **.gitignore**
  * **VERY IMPORTANT** : uncomment **config.order = :random** in **spec/spec_helper.rb**
  * Other options are up to you
  * Include factory bot syntax method in *spec/rails_helper.rb* :
      ```ruby
      config.include FactoryBot::Syntax::Methods
      ```
  * Include shoulda-matchers configuration in *spec/rails_helper.rb* :
      ```ruby
      Shoulda::Matchers.configure do |config|
        config.integrate do |with|
    		  with.test_framework :rspec
      		with.library :rails
      	end
      end
      ```

* Husky :  
  * run `npm install husky --save-dev`
  * add husky hooks in **package.json** :   
      ```json
        "husky": {
          "hooks": {
            "pre-commit": "rubocop && annotate",
            "pre-push": "rspec"
          }
        }
      ```  

* Figaro :  
  * run `bundle exec figaro install`
  * check that **/config/application.yml** is created and is listed in **.gitignore** 

* Database :  
  * edit **config/database.yml**

* Circle CI :  
  * create file **.circleci/config.yml**

* Removing useless generators :  
  * add the following lines in **application.rb** :   
    ```ruby
      config.generators do |g|
        g.system_tests = nil
        g.assets false
        g.helper false
        g.stylesheets false
      end
    ```  

* Docker :  
  * create file **docker-compose.yml**
  * check that Docker is properly installed with the command `docker run hello-world`
  * check that docker-compose is properly installed with the command `docker-compose --version`
  * check that you can build the dependencies with the command `docker-compose up dependencies`
  * check that your services are up with the command `docker-compose ps`
  * setup the database with `rails db:create db:migrate` 
  * Launch local server with `rails s`
