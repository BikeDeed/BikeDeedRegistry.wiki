* install Docker on your Mac
* export NODE_ENV=development
* export RAILS_ENV=development
* cd ~
* git clone https://github.com/BikeDeed/BikeDeedRegistry.git
* cd BikeDeedRegistry
* docker-compose build
* docker-compose up -d
* docker exec -it bikedeedregistry_app_1 /bin/bash
* rake db:setup
* rake seed_test_users_and_bikes
* in browser go to localhost:3001
* log in as user@example.com/please12