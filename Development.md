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

(If you are using boot2docker, you need to do the following commands in a "boot2docker terminal")

    git clone git@github.com:matematikk-mooc/mmooc
    cd mmooc
    ./mgit clone

Edit the configuration file

    cp env-example env
    vim env

Boot it

    ./mm boot

# Start the development container

    ./mm dev

# Set up development container

    apt-get install tmux ack-grep vim emacs-nox
    git remote add upstream https://github.com/instructure/canvas-lms.git
    cat <<EOF > ~/.npmrc 
    unsafe-perm = true
    EOF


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

# Start dev server

    bundle exec rails s

# Other useful stuff
## Generating a self signed SSL certificate for use with HAProxy

    SUBJECT='/C=US/ST=California/L=San Francisco/CN=test@example.com'
    openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout example.key -out example.crt -subj "$SUBJECT"
    cat example.crt example.key > example.pem

## Making releases

To be documented ...

## Running selenium tests

    docker run -d -p 4444:4444 --name=selenium selenium/standalone-firefox

## Running 'mark as done' tests

    bundle exec rspec spec/apis/v1/context_module_items_api_spec.rb:1137 spec/models/context_module_progression_spec.rb:220 spec/presenters/mark_done_presenter_spec.rb 
    bundle exec rspec spec/selenium/context_modules_student_spec.rb:391  

Remember to inlcude `--link=selenium:selenium`in `docker run` command

# Solutions to known problems

## boot2docker

### Clock is wrong

See https://github.com/boot2docker/boot2docker/issues/290

    sudo ntpclient -s -h pool.ntp.org

# Old stuff. Don't read this

If you are using boot2docker:

    ./b2d init

To keep local Canvas changes in sync with boot2docker VM guest:

    ./b2d watch

*End boot2docker section*

Copy dependencies and configuration from the pre-installed canvas.

    docker run --rm -v $(pwd)/canvas-lms:/canvas-lms mmooc/canvas cp -a /opt/canvas-lms/vendor/bundle /canvas-lms/vendor
    docker run --rm -v $(pwd)/canvas-lms:/canvas-lms mmooc/canvas cp -a /opt/canvas-lms/node_modules /canvas-lms
    docker run --rm -v $(pwd)/canvas-lms:/canvas-lms mmooc/canvas cp -a /opt/canvas-lms/.bundle /canvas-lms/
    docker run --rm -v $(pwd)/canvas-lms:/canvas-lms mmooc/canvas cp /opt/canvas-lms/Gemfile.lock /canvas-lms/
    docker run --rm -v $(pwd)/canvas-lms:/canvas-lms mmooc/canvas /bin/bash -c "cp /opt/canvas-lms/config/*.yml /canvas-lms/config"

Compile assets

    docker run --rm -t -i -P -v $(pwd)/canvas-lms:/canvas-lms --link db:db -w /canvas-lms mmooc/canvas bundle exec rake canvas:compile_assets