* ssh staging.bikedeed.io 
* cd ~
* git clone https://github.com/BikeDeed/BikeDeedRegistry.git
* cd BikeDeedRegistry
* sudo su
* export RAILS_ENV=staging
* export NODE_ENV=staging
* docker-compose -f docker-compose-staging.yml build
* docker-compose -f docker-compose-staging.yml up -d
* docker exec -it bikedeedregistry_app_1 /bin/bash
* rake db:setup
* rake seed_test_users_and_bikes
* in browser go to https://staging.bikedeed.io
* log in as user@example.com/please12