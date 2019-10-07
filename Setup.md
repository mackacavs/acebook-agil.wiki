# Estimation

We chose to use a 'poker card' method to estimate the cards in Trello.  Each member of the team had a set of post it notes with 1, 3, 7 & 14 on them (representing the number of hours we thought a task might take).  One person read out the task then we all voted wth our cards, discussed any outliers and usually went with an average score.

# Test Coverage

Added the rubocop and simplecov gems, using Makers Academy Rubocop.yml file

# CI/CD

We decided to use Circle CI (https://circleci.com/docs/2.0/language-ruby/) - All config is in .circleci/config.yml plus we added the following to the .rspec file 

--format RspecJunitFormatter
--out rspec.xml

To log into Circle CI go to circleci.com, login using github account, select acebook-agil and click button to follow -> you are then taken to the https://circleci.com/dashboard and can see each run of rspec for the project.
