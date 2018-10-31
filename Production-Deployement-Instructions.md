* export NODE_ENV=development
* export RAILS_ENV=development
* cd ~
* git clone https://github.com/BikeDeed/BikeDeedRegistry.git
* cd BikeDeedRegistry
* docker-compose build
* docker-compose up -d -e RAILS_ENV='development' -e NODE_ENV='development'
* docker exec -it bikedeedregistry_app_1 /bin/bash
* export NODE_ENV=production
* export RAILS_ENV=production
* rake db:setup
* rake seed_test_users_and_bikes
* in browser go to localhost:3001
* log in as user@example.com/please12