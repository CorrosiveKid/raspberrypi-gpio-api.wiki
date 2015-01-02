## Getting Started ##

### Step 1 - Installing Pip ###
```shell
pi@raspberrypi ~ $ sudo apt-get install python-pip
```
### Step 2 - Installing Requirements ###
```shell
pi@raspberrypi ~ $ cd raspberrypi-gpio-api
pi@raspberrypi ~/raspberrypi-gpio-api $ sudo pip install -r requirements.txt

```
Above command should successfully install the required dependencies.
### Step 3 - Run the development web server ###
```shell
pi@raspberrypi ~/raspberrypi-gpio-api $ sudo python flask-api.py

```
That should start the development server up.
### Step 4 - Test the API ###
To test if the API is running properly, open up a browser and call the ping url of the API - **{{Your RPi IP Address}}/api/v1/ping/**

If the API is running properly, you should see something like this on your browser.
```
{
    'api_name': 'RPi GPIO API',
    'response': 'pong',
    'status': 'SUCCESS',
    'version': '1.0'
}
```
You're all set! :D