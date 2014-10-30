# Architecture

The system requires one or more linux servers running [Docker][docker].

# First time setup

Configuration

    curl -L -O https://raw.githubusercontent.com/matematikk-mooc/mmooc/master/env-example
    mv env-example env
    vi env

Create volume containers

    docker_run -v /var/log/apache2 -v /opt/canvas-lms/log --name=web-data busybox /bin/echo "Volume created"
    docker_run -v /var/lib/postgresql/9.1/main --name=db-data busybox /bin/echo "Volume created"

Set up the postgresql cluster, create database users and schemas.

    docker run --rm -t -i --env-file=env --user=root --volumes-from=db-data mmooc/db /bin/bash /root/initdb

Start the PostgreSQL container.

    docker run -d -P --env-file=env --volumes-from=db-data --name=db mmooc/db

Then we need create tables and other schema objects, and insert initial data. 

    docker run --rm --env-file=env -w /opt/canvas-lms --link db:db mmooc/canvas bundle exec rake db:initial_setup

Finally we can start up the rest of the containers.

    docker run -d -P --env-file=env --name=cache mmooc/cache
    docker run -d -P --env-file=env --volumes-from=web-data --link=db:db --link=cache:cache --name=web mmooc/canvas
    docker run -d -p 80:80 -p 443:443 --env-file=env --link=web:web --name=haproxy mmooc/haproxy
    docker run -d --env-file=env --volumes-from=web-data --link db:db --link=cache:cache--name=jobs mmooc/canvas /opt/canvas-lms/script/canvas_init run

# Upgrading

    docker pull IMAGE
    docker stop CONTAINER
    docker rm CONTAINER
    docker run ...

# Process management

# Metrics

# Logs

STDOUT and STDERR from the process running inside a container

    docker logs [db|cache|web|haproxy|jobs]

Apache log files

    docker run --rm -t -i --volumes-from=web-data busybox /bin/sh
    # ls /var/log/apache2
    docker run --rm -t -i --volumes-from=web-data busybox /bin/tail /var/log/apache2/access.log

Rails log

    docker run --rm -t -i --volumes-from=web-data busybox /bin/tail /opt/canvas-lms/log/production.log

Canvas error messages are logged to a table. For errors in the web app:

    docker run --rm -t -i --link db:db mmooc/tools /bin/bash
    psql --host=$DB_PORT_5432_TCP_ADDR --port=$DB_PORT_5432_TCP_PORT --username=canvas canvas_production
    \x on
    select * from error_reports;

For errors in the jobs queue:

    docker run --rm -t -i --link db:db mmooc/tools /bin/bash
    psql --host=$DB_PORT_5432_TCP_ADDR --port=$DB_PORT_5432_TCP_PORT --username=canvas canvas_queue_production
    \x on
    select last_error from delayed_jobs order by updated_at desc;

FIXME logs for haproxy and redis

## Log rotation

FIXME

# Backups

# Test releases

Docker images that are test releases will be tagged with `:test`

[docker]: http://www.docker.com