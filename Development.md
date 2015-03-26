# Overview of Github repositories

| Repository | Description |
|---|---|
| mmooc | Utility repository for the Matematikk-MOOC project |
| mmooc-docker-* | Several repositories for building docker images. (One per image) |
| matematikk-mooc.github.io | The homepage source |
| frontend | Custom javascript and CSS  for Canvas-LMS |
| canvas-lms | Fork of Instructor Canvas LMS |

# Overview of Docker images

| Image | Repository | Description |
|---|---|---|
| mmooc/db      | mmooc-docker-db      | PostgreSQL
| mmooc/cache   | mmooc-docker-cache   | Redis
| mmooc/canvas  | mmooc-docker-canvas  | Canvas, Apache with Phuison Passenger
| mmooc/haproxy | mmooc-docker-haproxy | SSL termination, potential for load balancing
| mmooc/tools   | mmooc-docker-tools   | Useful utilities for interacting with the production system
| mmooc/dev     | mmooc-docker-dev     | Development environment (builds on mmooc/canvas)

# Setting up the development environment

    git clone git@github.com:matematikk-mooc/mmooc
    cd mmooc
    ./mgit clone

Edit the configuration file

    cp env-example env
    vim env

If you are using boot2docker
    
    boot2docker up
    eval $(boot2docker shellinit)

Boot it

    ./mm boot

Start the development container

    ./mm dev

# Syncing upstream

    cd canvas-lms
    git fetch upstream
    git checkout master
    git merge upstream/master

## Update dependencies etc.

    bundle update
    npm update
    bundle exec rake db:migrate
    bundle exec rake db:load_notifications
    # and possibly (takes a long time ...)
    bundle exec rake canvas:compile_assets

# Other useful stuff
## Generating a self signed SSL certificate for use with HAProxy

    SUBJECT='/C=US/ST=California/L=San Francisco/CN=test@example.com'
    openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout example.key -out example.crt -subj "$SUBJECT"
    cat example.crt example.key > example.pem

## Running selenium tests

    docker run -d -p 4444:4444 --name=selenium selenium/standalone-firefox

Remember to inlcude `--link=selenium:selenium`in `docker run` command

## Running 'mark as done' tests

    bundle exec rspec spec/apis/v1/context_module_items_api_spec.rb:1137 spec/models/context_module_progression_spec.rb:220 spec/presenters/mark_done_presenter_spec.rb 
    bundle exec rspec spec/selenium/context_modules_student_spec.rb:391  

# Solutions to known problems

## boot2docker

### Clock is wrong

See https://github.com/boot2docker/boot2docker/issues/290

    sudo ntpclient -s -h pool.ntp.org

