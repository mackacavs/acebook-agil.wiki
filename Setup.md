# Estimation

We chose to use a 'poker card' method to estimate the cards in Trello.  Each member of the team had a set of post it notes with 1, 3, 7 & 14 on them (representing the number of hours we thought a task might take).  One person read out the task then we all voted wth our cards, discussed any outliers and usually went with an average score.

# Test Coverage

Added the rubocop and simplecov gems, using Makers Academy Rubocop.yml file

# CI/CD

We decided to use Circle CI (https://circleci.com/docs/2.0/language-ruby/) - All config is in .circleci/config.yml plus we added the following to the .rspec file 

--format RspecJunitFormatter
--out rspec.xml

To log into Circle CI go to circleci.com, login using github account, select acebook-agil and click button to follow -> you are then taken to the https://circleci.com/dashboard and can see each run of rspec for the project.


# Heroku

To install Heroku, use brew : brew tap heroku/brew && brew install heroku
Log in by typing 'heroku login -i' on terminal.

We then followed the Deploying to Production section of the instructions in https://codingitwrong.com/2018/07/02/rails-the-easiest-way-to-create-a-web-service.html.  And then used the instructions in https://devcenter.heroku.com/articles/getting-started-with-rails5 to create a 'Hello World' welcome page.

rails server will run the app on localhost 3000

To deploy code to heroku, we needed to merge our branch into master and run git push heroku master which will push the production code to https://hidden-ocean-16005.herokuapp.com/.

Note - for future reference the circleci config parrelelism determines how many builds heroku will run, if you are on the free version you can only have one instance and therefore this parameter should be 1 or any extra build will fail.


