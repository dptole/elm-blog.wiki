# Using docker to run the blog locally

In order to easily recreate the blog locally you can use the docker installer [here][docker_installer] and a local server will be available at http://localhost:9090/elm-blog/ (prod with Nodejs) and http://localhost:8080/src/Main.elm (dev with elm reactor).

```shell
git clone https://github.com/dptole/elm-blog
bash elm-blog/docker/install-container.sh
```