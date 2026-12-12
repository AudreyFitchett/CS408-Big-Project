# LazyGirl Workouts

This is a simple workout manager app that generates random workouts based on user input. 

It includes:
- workout generator
- workout history search page
- workout detail page
- exercise search page
- exercise search page

## Running it locally
In order to run the app, you'll need to install Django. Version 6 or above works best with this code. 
If you don't have python installed on your computer, you'll need download it from https://www.python.org/downloads/.

```
python3 -m pip install Django
```

To run the app, do:
```
python3 manage.py runserver
```
Then open http://127.0.0.1:8000/lzwrkts.

Tests can be run using the command
```
python3 -m pytest
```

## Running it not locally
The deploy/ folder has everything needed to run this on a standard Amazon Linux 2023 or Ubuntu EC2 instance.
This project used an Ubuntu EC2 instance.

Once an instance is created, make a key pair and save the .pem file somewhere safe and make sure it's private. To do that, you can use the command: 
```
chmod 400 ~/keys/webdev.pem
```

### Configure the server
The following commands only need to be done once:
```
scp -i ~/keys/mykey.pem -r deploy ubuntu@<PUBLIC-IP>:~
ssh -i ~/keys/mykey.pem ubuntu@<PUBLIC-IP>
sudo bash deploy/setup-ec2.sh
```

### Deploying changes
This command can be done every time you change something. From the project folder on your own machine:
```
./deploy/deploy.sh -h <PUBLIC-IP> -i ~/keys/webdev.pem
```
It runs the tests, copies the source with rsync, installs production dependencies on the server, restarts the service, and checks /api/health.

## Automated tests
The automated tests run every time the app is deployed, but you can also run it using the following command:
```
python3 -m pytest
```