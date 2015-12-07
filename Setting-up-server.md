Below are the instructions to set it up in a Ubuntu system

## Setting Up Environment

* Install Python Dev

<pre>
sudo apt-get install python-dev
</pre>


* Install virtualenv

<pre>
sriram@ubuntu:/space$ sudo pip install virtualenv
</pre>

Note: If pip is not installed in the machine, install pip using the command <pre>sudo apt-get install python-pip</pre> . This will install a old version of pip. Please update it to the latest pip version with command 

<pre>
pip install --upgrade pip
</pre>

* Create a virtual environment

<pre>
sriram@ubuntu:/space$ virtualenv venv
</pre>

* Activate the virtual environment

<pre>
sriram@ubuntu:/space$ cd venv/
sriram@ubuntu:/space/venv$ source bin/activate
(venv)sriram@ubuntu:/space/venv$ 
</pre>

## Check out the code

> Make sure you check out the code while you are in the virtual base directory.

<pre>
(venv)sriram@ubuntu:/space/venv$ git clone https://github.com/sriramrathinavelu/chennairains2015.git
</pre>

If you get an error "git command not found" please install git using the command <pre>sudo apt-get install git</pre>

If you get a permission denied error, you will have to generate public keys and update the github ssh keys or clone your own repository. you can find help on this topic online

## Installing Python Components

You can either install it the easier way or if you feel like you are having lot of time to spend on installation feel free to install it the normal way. 

### Easier way

* You can install all of the python components with a single command

<pre>
$ cd chennairains
$ pip install -r requirements.txt
</pre>


#### Mongo DB

* Installation

Use instructions from official mongodb website to install it (Server being a ubuntu machine, I used the instructions from the link https://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/)

* Setting Up Db (Schema)

<pre>
$ mongo
</pre>

Use the command mongo to activate the mongo db client shell

<pre>
> use ChennaiRains
</pre>

use this command to create a new database (schema) called SAT

* Setting up a User

<pre>
> db.createUser({user:"CRadmin", pwd:"CRadmin", roles:[{role:"readWrite", db:"ChennaiRains"}]})
Successfully added user: {
        "user" : "SATadmin",
        "roles" : [
                {
                        "role" : "readWrite",
                        "db" : "SAT"
                }
        ]
}
</pre>

Use this command to create a new user called SATadmin in mongodb. django will connect with mongo db using this user

### Start collecting tweets into the database

<pre>
cd twitterstream-to-mongodb-master/src
python twitterstreamtomongodb.py --oauth=oauth-example.json --server=localhost --port=27017 --database=ChennaiRains --dbauth=dbauth.json --track=terms-example.txt
</pre>
