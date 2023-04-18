Pull the Mongo Database DB image from Docker Hub

```sh
docker pull mongo
```

Run an instance of the mongo database

```sh
docker run --name mongodb --network webnetwork mongo
```

Note that the network flag is required so that the API can communicate with the database.

To stop the database, execute the following command on the console:

```sh
docker stop mongodb
```

You may start the database at a later time via

```sh
docker start mongodb
```
