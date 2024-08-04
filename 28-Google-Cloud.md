# Setting Personal Website using Google Cloud

* set an Ubuntu VM instance (for free)
  * free machine: e2-micro (2 vCPUs, 1GB memory)
  * set the ip as static
  * install apache. nice [guide](https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-ubuntu-20-04)
* buy a domain (say, abc.com). I used Google Domains. 
  * in `Custom records` section, add the followings:
    * Host name/Type/TTL/Data: abc.com/A/1 hour/ip address
    * Host name/Type/TTL/Data: www.abc.com/CNAME/1  hour/abc.com

* for now, http only. to run with https, need more - certificate, and it seems to be costing.. here is one [article](https://web.dev/enabling-https-on-your-servers/)

# Setting ssh/sftp access

Assuming gcloud is already installed... 

From the new account:
* From the local terminal, run `gcloud auth login`
* Go to VM instances page.
 * Under *Connect*, click *down arrow*
 * Select *View gcloud command*. It will show something like
 ```gcloud compute ssh --zone "[zone name]" "[instance name]"  --project "[project name]"```
* From the local terminal, copy the command and run. 
 * If the user name of the VM instance is different from the user name of the local machine, add *user name* to the command like this:
 ```gcloud compute ssh --zone "[zone name]" "[user name]@[instance name]"  --project "[project name]"```
 * gcloud will set up all necessary private/public keys. 
* Then, I can do `ssh [user name]@[ip address / host name]` (or `sftp`)