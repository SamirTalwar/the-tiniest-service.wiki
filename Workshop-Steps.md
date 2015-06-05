0. Beforehand:
    1. "If you're on Windows or Mac, download and install boot2docker [>= 1.5] and run `boot2docker init`."
    2. "If you're on Linux, install Docker [>= 1.5]."
    3. "Make sure you can run the command `docker run --rm -it busybox echo Hello`."

1. Fork and clone [this repository](https://github.com/SamirTalwar/the-tiniest-service) .

2. [Facilitators] A bit of explanation while everyone gets that cloned. [10 minutes]
    1. Explain Docker.
    2. Explain the web service.

3. Deploy the application locally using Docker. [30 minutes]
    1. Write a Dockerfile using the busybox base image. [15 minutes]

       > You care about the following commands: FROM, EXPOSE, COPY, RUN and ENTRYPOINT.
       > Go to the docs at http://docs.docker.com/reference/builder/ and start writing your Dockerfile.

    2. Come up with a name for your excellent service!

    3. Build your Docker image.

            docker build --tag=$YOURNAME .
            docker images

    4. Let's run your Docker container.

            docker run --rm -it -p 8080:8080 --name=$YOURNAME $YOURNAME

    5. Check out your web service at http://$(boot2docker ip):8080/ .

    6. Commit!

4. Deploy the container remotely.
    1. Create an account on [Docker Hub](https://hub.docker.com/).

    2. Re-tag the image to include your Docker Hub username using `docker tag`.

    3. Push the image to Docker Hub using `docker push`.

    4. Run your container as before but on the remote host using the `-H` switch. (A host will be provided.)

       You may need to `unset DOCKER_TLS_VERIFY`, and `export DOCKER_TLS_VERIFY=1` when you need to talk to your local node. This becomes easier if you use separate shells for local and remote Docker management.

    5. Find out which port is being forwarded using `docker port`.

    6. Check it out!

7. Configure Nginx to behave as a reverse proxy for your container.