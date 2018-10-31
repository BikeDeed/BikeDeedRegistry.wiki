* cd ~
* git clone https://github.com/BikeDeed/BikeDeedRegistry.git
* cd BikeDeedRegistry
* vi ./app/controllers/application_controller.rb and change protocol from http to https
* sudo su
* export NODE_ENV=development
* export RAILS_ENV=development
* docker-compose build
* docker-compose up -d
* docker exec -it bikedeedregistry_app_1 /bin/bash
* rake db:setup
* rake seed_test_users_and_bikes
* in browser go to https://staging.bikedeed.io
* log in as user@example.com/please12