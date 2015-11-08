Welcome to the delayd2 wiki!

# How to do benchmarking

## delayd2 server

Export variables:

```sh
export AWS_REGION=
export AWS_SECRET_ACCESS_KEY=
export AWS_ACCESS_KEY_ID=

# postgres://delayd2:delayd2test@127.0.0.1/delayd2?sslmode=disable&connect_timeout=10
export DELAYD2_DSN=

export DELAYD2_QUEUE_NAME=
```

Launch the server:

```sh
docker run -d --name delayd2 --net host \
  -e AWS_ACCESS_KEY_ID \
  -e AWS_REGION \
  -e AWS_SECRET_ACCESS_KEY \
  -e DELAYD2_DSN \
  -e DELAYD2_NUM_CONSUMER_FACTOR=100 \
  -e DELAYD2_NUM_RELAY_FACTOR=10 \
  -e DELAYD2_QUEUE_NAME \
  -e DELAYD2_REGION=$AWS_REGION \
  -e DELAYD2_SHUTDOWN_DURATION=600 \
  nabeken/delayd2:latest server && docker logs -f delayd2
```

## delayd2 bench send

Export variables:

```sh
export AWS_REGION=
export AWS_SECRET_ACCESS_KEY=
export AWS_ACCESS_KEY_ID=

export DELAYD2_QUEUE_NAME=
export DELAYD2_TARGET_QUEUE_NAME=
```

Launch the client:

```
docker run -it --rm --net host \
  -e AWS_ACCESS_KEY_ID \
  -e AWS_REGION \
  -e AWS_SECRET_ACCESS_KEY \
  -e DELAYD2_QUEUE_NAME \
  -e DELAYD2_REGION=$AWS_REGION \
  -e DELAYD2_TARGET_QUEUE_NAME \
  nabeken/delayd2:latest bench send -n 100 -d 0
```

## Stopping container

Please use `-t` option with `docker stop`:

```sh
docker stop -t 600 delayd2
```

## Prepare database

```sh
docker run -it --net host postgres:9.4 \
  psql -U delayd2 -h 127.0.0.1 delayd2
```