# docker file most important for docker containerization
FROM ubuntu:latest

WORKDIR /app

COPY main.c .

# Cammad for docker  docker compiler
RUN apt-get update && \
    apt-get install -y build-essential

RUN gcc main.c -o main

CMD ["./main"]



# 29 minute 54 second complete 

