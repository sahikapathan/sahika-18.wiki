**STEPS OF LOGIN PAGE**
1.First open the play with Docker 
2.create new instance 
3.add this code:
4.Go to docker hub & login 

CODE:
docker pull hello-world
docker images
docker run hello-world 

Search "busybox" in Docker Hub 

docker pull busybox:1.32.0
docker images 
docker run busybox:latest

docker pull elmsln/haxcms
docker run -p 80:80 elmsln/haxcms

5. click open port and enter a port "80" and click ok.
6.after this we find a user name and password, copy them and reload the file then we find the HAXcms login page,enter the user name and password.
7.we find our site.

**CODE FOR VOTE APP**
docker network create --driver overlayer vote 

docker network ls

docker node ls

docker service create --network vote --name voteapp --replicas 6 -p 8080:80 docker/example-voting-app-vote


docker service ls 

docker service ps voteapp 
 

docker r 
cat <<EOF > ngrok.yml
authtoken: YOUR_NGROK_AUTHTOKEN
tunnels:
  myapp:
    proto: http
    addr: 192.168.0.67:8000
EOF




