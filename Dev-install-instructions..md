* install virtualbox on your Mac
* install vagrant on your Mac
* cd ~
* git clone https://github.com/BikeDeed/BikeDeedRegistry.git
* cd BikeDeedRegistry
* vagrant up
* vagrant ssh
* cd /vagrant
* rvm install "ruby-2.5.1"
* bundle install
* echo eatshit > log/development.log
* bundle exec foreman start -f Procfile_development
* rake db:setup
* rake seed_test_users_and_bikes
* in browser go to localhost:3001
* log in as user@example.com/please12