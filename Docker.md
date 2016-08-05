# Use Docker (actually docker compose) to see seminaria in action

There is a Dockerfile and docker-compose.yml which loads 
ruby 2.3, installs databases, copy the seminaria project etc etc.

You have to change the docker-compose.yml in order to set 
password and secret keys.

    # git clone https://github.com/donapieppo/seminaria.git
    # cd seminaria
    # vi docker-compose.yml                       # in order to set secret keys
    # docker-compose run web rake db:create       # create seminaria database  
    # docker-compose run web rake db:schema:load  # loads seminaria schema
    # docker-compose run web up

Now verify that `rails server -b 0.0.0.0` is running:

    # docker-compose ps

shoud return something like

```bash
     Name                    Command               State           Ports          
---------------------------------------------------------------------------------
seminaria_db_1    docker-entrypoint.sh mysqld      Up      3306/tcp               
seminaria_web_1   bundle exec rails s -p 300 ...   Up      0.0.0.0:3000->3000/tcp 
```

Now you can open your browser to `http://127.0.0.1:3000`


    