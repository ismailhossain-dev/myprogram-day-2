<!-- Docker terminal command  -->
-------------------------------------------------
1.docker image --help=> dile dekbo pabo doker all camamd jodi vule jai tokon commad gola dekthee pabo

docker build -t myprogram-day-2 . => first cammad for docker build . I am compling test-c file (must need commmand)

2. docker ps => docker running(must need commmand)

3.docker run -it --rm myprogram-day-2:latest => means first container run then --rm means container off (must need commmand )

<!-- DOcker Client Commad where use computer terminal 50minute v:2 -->
1.docker -v => check docker version and install have or not 

2.docker pull hello-world=> start with hello world & docker image pull & docker image name is hello-world

3.docker create hello-world=> create a docker image or docker container 

4.docker start 580e2aa3950ce2dfa41f342ef46ef5f6ea3b1a3acd926fb3b558f653b7401fe8 => If i give docker create after that will give a dynamic id the id lik docker start 580e2aa3950ce2dfa41f342ef46ef5f6ea3b1a3acd926fb3b558f653b7401fe8

5. docker start -a 580e2aa3950ce2dfa41f342ef46ef5f6ea3b1a3acd926fb3b558f653b7401fe8=> 

6.docker ps => docker run. and ps means => process

7.docker container ls => docker ps er motho kaj kore and and shorcut holo docker ps 

8.docker container ls -la=> ei command dile previous jei command gola termianl remove ba  chalaichi agola peye jabo kinto agola run obostai takbe na mane history hisabe pabo

9.docker images => dile dekte pabo amader ki ki name image ache and amader image ache holo hello-world name e

10.docker system prune=> ei command dile docker image and habijabi jei jinish gola ache sob delete hoye jabe and eta hm nayeem vai dise cammad e 

11. docker container ls -la=> check korle dekbo sob kichu delete ouput PS C:\Users\mdmiz> docker container ls -la
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES

12.docker images => dile dekbo image gola ekono ache jodi agola delete korte chai tahole use korbo 

13.docker image --help=> dile dekbo pabo doker all camamd jodi vule jai tokon commad gola dekthee pabo

14.docker rmi myprogram => myprogram holo file name and ei commad tar mardome image delete kora hoi 

16.docker rmi -f id/filename => 14 number er ta kaj na korle eta divo

16.rmi diye jodi docker delete my images na hoi tahole "docker rm d821b0b07296"  eta divo  then  "docker rmi hello-world:latest"

17.docker run hello-world => create a docker image jodi image take tahole 


Ubuntu(optional) system ta kivabe kaj kore seta dekbo comput cammad er mardome
----------------------------------------------------------------------
1.docker run -it ubuntu=> 


Redis install and eta kivabe kaj kore seta dekbo pc command er mardome
----------------------------------------------------------------------





---------------------------------
Basic idea for docker 
----------------------------------
1.test-c => this is a image not container 

