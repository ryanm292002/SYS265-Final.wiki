# Requirement 7

## Install Docker
1. **sudo apt update**

2. Install some prereqs:
* **sudo apt install apt-transport-https ca-certificates curl software-properties-common**

3. Add GPG key for Docker repo
* **curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -**

4. Add Docker repo
* **sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"**

5. Select docker repo instead of Ubuntu repo
* **apt-cache policy docker-ce**

6. **sudo apt install docker-ce**

7. Run a status check
![docker](https://user-images.githubusercontent.com/71150744/166112846-5523454c-4cd6-4cc6-923c-792736c2d76f.PNG)

8. Add user to docker group (**CRUCIAL STEP**)
* **sudo usermod -aG docker admin**

9. The account should be able to run **docker info** with no error.

## Install Docker-compose

1. Save the executable 
**sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose**

2. Set permissions on the docker-compose command
**sudo chmod +x /usr/local/bin/docker-compose**

3. Verify install
**docker-compose --version**
 
## Install Nginx with GoLang backend
1. Curl files from https://github.com/docker/awesome-compose/tree/master/nginx-golang

2. Ensure files follow the directory structure:
<pre>
.
├── backend
│   ├── Dockerfile
│   └── main.go
├── docker-compose.yml
├── frontend
│   ├── Dockerfile
│   └── nginx.conf
└── README.md
</pre>

3. Run **sudo docker-compose up -d**

4. To verify install, run **curl localhost:80**

![dockerUP](https://user-images.githubusercontent.com/71150744/166115443-3987eef2-933d-45fe-be37-09739607005b.PNG)
