# Running a local Eureka server

If you're making changes to this module or you just want to test it out, you might want to run your own Eureka server locally for your client to connect to. The easiest way to do that is to run the [Eureka Docker image](https://hub.docker.com/r/netflixoss/eureka/).

### Run the server image
```shell
docker run -d --name eureka -d netflixoss/eureka:1.1.147
```

### Access the status page
`http://<DOCKER-MACHINE-IP>:<DOCKER-MACHINE-PORT>/eureka/`

For documentation on the Eureka API, see the [https://github.com/Netflix/eureka/wiki/Eureka-REST-operations](project wiki page).