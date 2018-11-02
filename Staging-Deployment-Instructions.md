* ssh staging.bikedeed.io 
* cd ~
* git clone https://github.com/BikeDeed/BikeDeedRegistry.git
* cd BikeDeedRegistry
* change "staging:" to "development" in config/database.yml and comment out "development:" lines.
* in app/controllers/application_controller.rb change line under "elsif Rails.env.development?" from "{ :protocol => "http" }" to "{ :protocol => "https" }"
* sudo su
* export RAILS_ENV=development
* export NODE_ENV=development
* docker-compose -f docker-compose-staging.yml build
* docker-compose -f docker-compose-staging.yml up -d
* docker exec -it bikedeedregistry_app_1 /bin/bash
* rake db:setup
* rake seed_test_users_and_bikes
* in browser go to https://staging.bikedeed.io
* log in as user@example.com/please12