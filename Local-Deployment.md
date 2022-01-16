## Local Deployment

### Pre-requisites
- Install Docker on your local machine. Below guide provides details for Ubuntu or any Linux system.    
[https://docs.docker.com/engine/install/ubuntu/ ](https://docs.docker.com/engine/install/ubuntu/ )

- Clone the project repository.
```
git clone https://github.com/ramazankilimci/grammar-checker.git
```

### Installation
- Go to the root directory where docker-compose.yaml file exists.
- Run the command `docker-compose up`.
- For Windows, run the command `docker ps | findstr "grammar"` to list running app containers.
- For Linux, run `docker ps | grep -i grammar`.
- If everything is fine, go to `http://127.0.0.1/` and you will reach the application.

### To run Django commands inside the container
1. Connect to application container: `docker exec -it container_name`.
2. Open shell: `python manage.py shell`. After this step, all commands should run in a python shell.
3. Import required application libraries.
4. Run your commands.