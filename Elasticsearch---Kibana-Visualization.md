*The following instructions assumes you already have a linux environment setup. These instructions do not work in a windows or MacOs environment.

# **I. Installing Elasticsearch**

## Step 1. Download and install archive (copy and paste the following commands one at a time in order)

wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-9.2.2-linux-x86_64.tar.gz

wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-9.2.2-linux-x86_64.tar.gz.sha512

shasum -a 512 -c elasticsearch-9.2.2-linux-x86_64.tar.gz.sha512

tar -xzf elasticsearch-9.2.2-linux-x86_64.tar.gz
cd elasticsearch-9.2.2/

## Step 2. set up node for connectivity

Update the Elasticsearch configuration on this first node so that other hosts are able to connect to it by editing the settings in [elasticsearch.yml](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/configure-elasticsearch):

Open elasticsearch.yml in a text editor.

In a multi-node Elasticsearch cluster, all of the Elasticsearch instances need to have the same name.

In the configuration file, uncomment the line #cluster.name: my-application and give the Elasticsearch instance any name that you’d like:

cluster.name: elasticsearch-demo

By default, Elasticsearch runs on localhost. For Elasticsearch instances on other nodes to be able to join the cluster, you need to set up Elasticsearch to run on a routable, external IP address.

Uncomment the line #network.host: 192.168.0.1 and replace the default address with 0.0.0.0. The 0.0.0.0 setting enables Elasticsearch to listen for connections on all available network interfaces. In a production environment, you might want to [use a different value](https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/networking-settings#common-network-settings), such as a static IP address or a reference to a [network interface of the host](https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/networking-settings#network-interface-values).

network.host: 0.0.0.0

Elasticsearch needs to be enabled to listen for connections from other, external hosts.

Uncomment the line #transport.host: 0.0.0.0. The 0.0.0.0 setting enables Elasticsearch to listen for connections on all available network interfaces. In a production environment you might want to [use a different value](https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/networking-settings#common-network-settings), such as a static IP address or a reference to a [network interface of the host](https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/networking-settings#network-interface-values).

transport.host: 0.0.0.0

Save your changes and close the editor.

## Step 3. Start elasticsearch

Run the following command to start Elasticsearch from the command line:

./bin/elasticsearch

By default, Elasticsearch prints its logs to the console (stdout) and to the <cluster name>.log file within the [logs directory](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/important-settings-configuration#path-settings). Elasticsearch logs some information while it is starting, but after it has finished initializing it will continue to run in the foreground and won’t log anything further until something happens that is worth recording. While Elasticsearch is running you can interact with it through its HTTP interface which is on port 9200 by default.

To stop Elasticsearch, press Ctrl-C.

[Security at startup](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-from-archive-on-linux-macos#security-at-startup)
When you start your first Elasticsearch node for the first time, it automatically performs the following security setup:

Generates [TLS certificates](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-from-archive-on-linux-macos#stack-security-certificates) for the [transport and HTTP layers](https://www.elastic.co/docs/deploy-manage/security/secure-cluster-communications#communication-channels)
Applies TLS configuration settings to [elasticsearch.yml](https://www.elastic.co/docs/deploy-manage/stack-settings)
Sets a password for the elastic superuser
Creates an enrollment token to securely connect Kibana to Elasticsearch
You can then start Kibana and enter the enrollment token, which is valid for 30 minutes. This token automatically applies the security settings from your Elasticsearch cluster, authenticates to Elasticsearch with the built-in kibana service account, and writes the security configuration to [kibana.yml](https://www.elastic.co/docs/deploy-manage/stack-settings).

Note
There are [some cases](https://www.elastic.co/docs/deploy-manage/security/self-auto-setup#stack-skip-auto-configuration) where security can’t be configured automatically because the node startup process detects that the node is already part of a cluster, or that security is already configured or explicitly disabled.

The password for the elastic user and the enrollment token for Kibana are output to your terminal.

We recommend storing the elastic password as an environment variable in your shell. For example:

export  ELASTIC_PASSWORD="your_password"

If you have password-protected the Elasticsearch keystore, you will be prompted to enter the keystore’s password. See [Secure settings](https://www.elastic.co/docs/deploy-manage/security/secure-settings) for more details.

To learn how to reset this password, refer to [Set passwords for native and built-in users in self-managed clusters](https://www.elastic.co/docs/deploy-manage/users-roles/cluster-or-deployment-auth/built-in-sm).

# ** II. Setting up Kibana**

## Step 1. Download archive


curl -O https://artifacts.elastic.co/downloads/kibana/kibana-9.2.2-linux-x86_64.tar.gz

curl https://artifacts.elastic.co/downloads/kibana/kibana-9.2.2-linux-x86_64.tar.gz.sha512 | shasum -a 512 -c -

tar -xzf kibana-9.2.2-linux-x86_64.tar.gz

cd kibana-9.2.2/

## Step 2. setup node for connectivity

Update the Elasticsearch configuration on this first node so that other hosts are able to connect to it by editing the settings in [elasticsearch.yml](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/configure-elasticsearch):

Open elasticsearch.yml in a text editor.

In a multi-node Elasticsearch cluster, all of the Elasticsearch instances need to have the same name.

In the configuration file, uncomment the line #cluster.name: my-application and give the Elasticsearch instance any name that you’d like:

cluster.name: elasticsearch-demo
By default, Elasticsearch runs on localhost. For Elasticsearch instances on other nodes to be able to join the cluster, you need to set up Elasticsearch to run on a routable, external IP address.

Uncomment the line #network.host: 192.168.0.1 and replace the default address with 0.0.0.0. The 0.0.0.0 setting enables Elasticsearch to listen for connections on all available network interfaces. In a production environment, you might want to [use a different value](https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/networking-settings#common-network-settings), such as a static IP address or a reference to a [network interface of the host](https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/networking-settings#network-interface-values).

network.host: 0.0.0.0

Elasticsearch needs to be enabled to listen for connections from other, external hosts.

Uncomment the line #transport.host: 0.0.0.0. The 0.0.0.0 setting enables Elasticsearch to listen for connections on all available network interfaces. In a production environment you might want to [use a different value](https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/networking-settings#common-network-settings), such as a static IP address or a reference to a [network interface of the host](https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/networking-settings#network-interface-values).

transport.host: 0.0.0.0

Tip
You can find details about the network.host and transport.host settings in the Elasticsearch [networking settings reference](https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/networking-settings).

Save your changes and close the editor.

[Enroll the node in an existing cluster](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-from-archive-on-linux-macos#existing-cluster)
To enroll new nodes in your cluster, create an enrollment token with the [elasticsearch-create-enrollment-token](https://www.elastic.co/docs/reference/elasticsearch/command-line-tools/create-enrollment-token) tool on any existing node in your cluster. You can then start a new node with the --enrollment-token parameter so that it joins an existing cluster.

Tip
Before you enroll your new node, make sure that it is able to access the first node in your cluster. You can test this by running a curl command to the first node.

If you can't access the first node, then modify your network configuration before proceeding.

Using a text editor, update the cluster.name in [elasticsearch.yml](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/configure-elasticsearch) to match the other nodes in your cluster.

In a separate terminal from where Elasticsearch is running, navigate to the directory where you installed Elasticsearch and run the elasticsearch-create-enrollment-token tool to generate an enrollment token for your new nodes.

./bin/elasticsearch-create-enrollment-token -s node
Copy the enrollment token, which you’ll use to enroll new nodes with your Elasticsearch cluster.

An enrollment token has a lifespan of 30 minutes. You should create a new enrollment token for each new node that you add.

From the installation directory of your new node, start Elasticsearch and pass the enrollment token with the --enrollment-token parameter.

./bin/elasticsearch --enrollment-token <enrollment-token>

Elasticsearch automatically generates certificates and keys in the following directory:

config/certs

You can repeat these steps for each additional Elasticsearch node that you would like to add to the cluster.

For more information about discovery and shard allocation, refer to [Discovery and cluster formation](https://www.elastic.co/docs/deploy-manage/distributed-architecture/discovery-cluster-formation) and [Cluster-level shard allocation and routing settings](https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/cluster-level-shard-allocation-routing-settings). 

## Step 3. Start Kibana

[Run Elasticsearch from the command line](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-from-archive-on-linux-macos#command-line)
Run the following command to start Elasticsearch from the command line:

./bin/elasticsearch

By default, Elasticsearch prints its logs to the console (stdout) and to the <cluster name>.log file within the [logs directory](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/important-settings-configuration#path-settings). Elasticsearch logs some information while it is starting, but after it has finished initializing it will continue to run in the foreground and won’t log anything further until something happens that is worth recording. While Elasticsearch is running you can interact with it through its HTTP interface which is on port 9200 by default.

To stop Elasticsearch, press Ctrl-C.

[Security at startup](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-from-archive-on-linux-macos#security-at-startup)
When you start your first Elasticsearch node for the first time, it automatically performs the following security setup:

Generates [TLS certificates](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-from-archive-on-linux-macos#stack-security-certificates) for the [transport and HTTP layers](https://www.elastic.co/docs/deploy-manage/security/secure-cluster-communications#communication-channels)
Applies TLS configuration settings to [elasticsearch.yml](https://www.elastic.co/docs/deploy-manage/stack-settings)
Sets a password for the elastic superuser
Creates an enrollment token to securely connect Kibana to Elasticsearch
**You can then start Kibana and enter the enrollment token**, which is valid for 30 minutes. This token automatically applies the security settings from your Elasticsearch cluster, authenticates to Elasticsearch with the built-in kibana service account, and writes the security configuration to [kibana.yml](https://www.elastic.co/docs/deploy-manage/stack-settings).

The password for the elastic user and the enrollment token for Kibana are output to your terminal.

We recommend storing the elastic password as an environment variable in your shell. For example:

export  ELASTIC_PASSWORD="your_password"

To learn how to reset this password, refer to [Set passwords for native and built-in users in self-managed clusters](https://www.elastic.co/docs/deploy-manage/users-roles/cluster-or-deployment-auth/built-in-sm).

[Configure Elasticsearch on the command line](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-from-archive-on-linux-macos#targz-configuring)

Elasticsearch loads its configuration from the following location by default:

$ES_HOME/config/elasticsearch.yml

The format of this config file is explained in [Configure Elasticsearch](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/configure-elasticsearch).

Any settings that can be specified in the config file can also be specified on the command line, using the -E syntax as follows:

./bin/elasticsearch -d -Ecluster.name=my_cluster -Enode.name=node_1


