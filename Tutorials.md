# Setting up Cloudbrain

## Option 1: Quick-start!

### Install liblo

On Linux, install the liblo package. 

If you're on OSX, make sure you have [homebrew](http://brew.sh/) and the OSX command line utilities installed
Then install liblo through brew
* `brew install liblo`

### Clone
* `git clone https://github.com/marionleborgne/cloudbrain.git`
* `cd cloudbrain`

### Install
* `python setup.py install --user`


## Option 2: Install cloudbrain from scratch 

### Setup 
* `python setup.py install`

#### RabbitMQ

* Install [RabbitMQ](https://www.rabbitmq.com) and start it.
* Create cloudbrain user: `rabbitmqctl add_user cloudbrain cloudbrain`
* Grant permissions: `rabbitmqctl set_permissions cloudbrain ".*" ".*" ".*"`

#### Cassandra
* Install [Cassandra](http://cassandra.apache.org) and start it.
* `cd cloudbrain/datastore`
* Generate Cassandra schema: `python generate_cassandra_schema.py`
* Execute schema: `bin/cqlsh -f <path_to_cassandra_schema>/cassandra_schema.cql`
* Start storing data: `python cloudbrain/subscribers/cassandra_pika_subscriber.py`

