```
$ docker login
```

```
$ cd simple-video-chat-docker
$ docker build -t kabigon/simple-video-chat:latest .
$ docker run -d -p 80:80 kabigon/simple-video-chat:latest
```

```
$ docker build -t kabigon/simple-video-chat:latest .
$ docker push kabigon/simple-video-chat:latest
```

```
$ docker run -d -p 8080:80 kabigon/simple-video-chat:latest --restart=always
```
