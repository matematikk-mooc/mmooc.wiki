#Solutions

## Reinstalling the system

This procedure will also delete all data!

    docker stop web db cache
    docker rm   web db cache
    docker rm web-data db-data
    ./mm boot

