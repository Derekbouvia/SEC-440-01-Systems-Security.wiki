# Federated Identity Lab

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/fed1.PNG)

## Overview of Steps for the Lab

Step 1: Create an OAuth “test” app on Github

Step 2: Configure a Flask webapp on xubuntu-wan that uses the Github OAuth “Test” app

Step 3: Monitor the OAuth process using Firefox Developer mode

Step 4: Create an OAuth “prod” app on Github

Step 5: Clone and update the Flask app to an AWS EC2 instance - and configure to use the OAuth “Prod” app

Step 6: Tech Journal and Reflection

## Step 1 -Create OAuth “Test” App in Github

- Under Settings->Developer Settings,-> OAuth Application, click register a new applicatiobn, create an OAUTH application in Github which will generate
- A client ID (this is public)
- A client Secret (guard this like a private key)
- You will need to specify the Home Page and Callback URL of your application similar to the screenshot below
![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/fed2.PNG)

## Step 2: Get your Test environment up and running.
- Create a Flask web app to run under python3's “venv” module

- The web app source [code](https://requests-oauthlib.readthedocs.io/en/latest/examples/real_world_example.html#real-example) works, but you are going to need to adjust it so that sensitive data is not mixed with your source code and that the application runs over tls (self signed is just fine). See the demo for specific guidance.

- 1.Install necessary packages:

`apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev`

`apt install python3.10-venv`

- Use pip to install python package virtualenv

`pip3 install virtualenvwrapper`

- Customize the Flask app
- Mkdir oauthlab and cd to that directory
- In terminal enter the following commands

`mkdir oauthlab`

`cd oauthlab`

- Create a creds.json file and copy the code below inside
In terminal enter the following commands

`sudo nano creds.json`

- Enter the follow code in the creds.json file

```
{
    "client_id":"potato",
    "client_secret":"carrot",
    "authorization_base_url":"https://github.com/login/oauth/authorize",
    "token_url":"https://github.com/login/oauth/access_token"
}
```

* Replace potato with the client id from the oauth Test app

* Replace carrot with the client secret generated from the oauth Test app


- Create your webapp.py file

`sudo nano webapp.py`

* Copy [Flask Web App Code](https://requests-oauthlib.readthedocs.io/en/latest/examples/real_world_example.html#real-example) to a file called webapp.py

* Some customizations:
  * Have it “import json”
  * Have it read in creds.json

```
fileObject = open("creds.json", "r")
jsoncontent = fileObject.read()
creds = json.loads(jsoncontent) 
```

  * Change variables to use values from json file. E.g:
```

client_id = creds['client_id']
client_secret = creds['client_secret"]

```
  * Change last block to use SSL

```

if __name__ == "__main__":
    # This allows us to use a plain HTTP callback
    os.environ['OAUTHLIB_INSECURE_TRANSPORT'] = "1"

    app.secret_key = os.urandom(24)
    # app.run(debug=True)
    app.run(ssl_context="adhoc")

```

- Create and use virtual environment

- Enter the following commands into the terminal

```

python3 -m venv venv
source venv/bin/activate

```

- Install wheel using pip

`pip3 install wheel`

* Install requirements

```
pip3 install Flask
pip3 install pyOpenSSL
pip3 install requests_oauthlib

```

- Run the app:

`python3 webapp.py`

- Open local Firefox and browse to https://127.0.0.1:5000/
- Should see the JSON content of the users github profile!

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/OAUTH1.PNG)

## Step 3: Monitor the OAuth Process
Using Firefox and the Web Developer/Network Tool, capture all the client requests to your application and Oauth Provider. Refer to this for the Analysis deliverables below.

- Open firefox, and open tools, web developer tools redo, select network, select the settings wheel and select persist logs, then go back to terminal and rerun the python3 webapp.py command, open the https://127.0.0.1:5000 link

This is what happens when you first log in

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/FIL2.png)
![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/FIL3.png)

# Analysis (DO DELIVERABLE 2 FIRST)
## Deliverable 1. Find the initial communication with your application running on https://127.0.0.1:5000/. Note the redirect to github.com. Provide a screenshot similar to the one below that shows the first communication with github.

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/FIL4.png)

## Deliverable 2. Provide a screenshot showing a preview of the response from the first successful request (Code 200) to github similar to the one below.

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/FIL1.png)

## Deliverable 3. Find the following Post Request and examine the Request parameters. - - What did you find? (No screenshots please)

- Password in plain site

- Log in and find the post request below

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/FIL5.png)

Look at the request and document your findings.

## Deliverable 4. Hunt down the response to:

[https://github.com/login/oauth/authorize?client_id=YOURCLIENTID&response_type=code&state=YOURSTAT]

(https://github.com/login/oauth/authorize?client_id=b25afc5e15409aa4c446&response_type=code&state=CzKIUeOT9isuRVOxUSOHvnbCBqVVKA)E. 

- Take a screenshot of the authorization code similar to the one below

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/FIL6.png)

- Click on the authorize message found earlier and look at the headers

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/FIL12.png)

## Deliverable 5. Find the successful GET to the github profile and display a preview that shows your github name
![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/FIL8.png)

## Deliverable 6. Upload your application to git, make sure your credentials are not uploaded. 

- Provide a screenshot that shows your src directory and a listing of your .gitignore file similar to the one below
- To do this enter the following commands in an xubuntu-lan terminal

`pip3 freeze > requirements.txt`

Upload your webapp.py and requirements file to github

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/FIL9.png)

## Step 4: Create OAuth “Prod App” for AWS EC2 Instance
- Create a new Ubuntu 22.04 LTS instance on AWS using the AWS Academy Learner Lab. Create or edit the associated EC2 Security group such that tcp/5000 is allowed through

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/FIL10.png)

## Repeat Step 1 to create a new Github OAuth App called Prod to use on your EC2 server. Make note of the new Client ID and Secret
- OAuth Settings in Github
- Under Settings->Developer Settings,-> OAuth Application, click register a new applicatiobn, create an OAUTH application in Github which will generate

- A client ID (this is public)
- A client Secret (guard this like a private key)
- You will need to specify the Home Page and Callback URL of your application similar to the screenshot below

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/FILProd1.png)
- After you create the Prod app, select create a client secret

## Step 5: Port and Configure your Webapp to EC2

- To connect to your instance, click on your instance id, click connect, and click connect again

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/FIL13.png)

## Reflection

- For most of this lab i thought things went pretty smoothly until the end where I kept getting a failed to connect to instance.
I was getting the error "Access denied by EC2 Instance Connect. Either your AWS credentials are not valid or you do not have access to the EC2 instance."
I was able to ssh into the box but that was it and Couldn't figure out what the issue was.