== Prod ==
=== Servers ===
ETL/Postgres DB server: <code>ernie1.eastus2.cloudapp.azure.com</code>
* CentOS Linux r7.4

The server is accessible over the Internet using SSH keys and two-factor authentication with Google Authenticator. Here are the steps to get access:
# <code>>ssh-keygen -t rsa -b 2048 -C "{your_email}@nete.com"</code>
# Have your Linux account created.
# Give your public key (<code>~/.ssh/id_rsa.pub</code>) to a team member to add on the server to <code>authorized_keys</code>
# Have a team memver to generate your Google Authenticator key. Install Authenticator mobile app and add a Time Based account using that key.
# <code>>ssh -i ~/{user}@ernie1.eastus2.cloudapp.azure.com</code>.
# <code>>ssh {user}@ernie1.eastus2.cloudapp.azure.com</code>.

=== DB ===
Postgres 9.6.5. 

==== Setup ====
See setup steps [https://github.com/NETESOLUTIONS/tech/wiki/Database-Recipes#Linux_Installation here].