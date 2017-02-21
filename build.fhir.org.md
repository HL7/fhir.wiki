## Ubuntu 16.04 install process

```sh
export DEBIAN_FRONTEND=noninteractive
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install ansible
echo "localhost ansible_connection=local" > /etc/ansible/hosts

ansible-galaxy install -r roles.yml
ansible-playbook  -vvv fhir-build.yml
```

## fhir-build.yml

```yaml
---
- hosts: all
  tasks:
    - debug: msg="hello world"
    - apt: name=rsync
    - user: name=fhir_upload comment="FHIR Upload" shell=/bin/bash
    - authorized_key: user=fhir_upload key="ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDRh4advuDXquHexIHn44hY5E1oO8iay98ogCe4iLd/SDwsG7WzE77dnMsFpMmSAdQqbSmNLGKX87v3du0CzgQiGB5E+u4QxAqWBwfTRRyyLaBOryW5KDIwBmNkZPoI4sA5MT/sliNg0Cpaygw5n1oQA9Bk1ehdAIWLFEjXD0J+LUDQ0LEueF+eUwdJbPQjiLy2KogZ7+9rjRofx8G1MxxZGjikuiKd2s+sM/7Ikens84itpCG0/B9DO32QKRA5Cpculq5u3EU05Crwx/cXYevSMhQwJnz7isY/t9aIFy4XExIeqxL8FSXFvyTN8uRFxbxuq2DSbUZ9JzB0ixJxHiChmaQPpIQ8LkhUxJaBsEohb1S4BMKonNrHNuIoJwEpeoU/52A70glAEuQPsja2HjXQCiGVGoAmWrbWG7w8XsiAqjpxZl8QE67kMh97A41oUJSRyPaAT5QN/J1N7jkM0/7I88/uZZODkU6L2ybWOi08TVjJqFwlNvXIgM16Yem5rAOUE6jQD0EMa9U8CPaeFr2YtwKThT1IIkXRlsvjqNB3xBYf0JrDzJwIXzZVrHHwsETy1y/+3bmxpFYLo6QS4eZDsr3Htuz3k+fDbbvC+TA+JZ+x4X3b+2QB/QF4VacSom1aMf3eyCaewocrDvW+weOF/8idjo4UplCQfaj7Pqs7tQ== fhir_upload@build.fhir.org"
    - file: path=/var/www state=directory mode=0755 owner=fhir_upload
    - file: path=/var/www/build.fhir.org state=directory mode=0755 owner=fhir_upload
  roles:
    - role: geerlingguy.git
    - role: geerlingguy.letsencrypt
    - role: geerlingguy.nginx
      nginx_remove_default_vhost: true
      nginx_extra_http_options: |
        gzip on;
        gzip_http_version 1.1;
        gzip_vary on;
        gzip_comp_level 6;
        gzip_proxied any;
        gzip_types text/plain text/html text/css application/json application/x-javascript text/xml application/xml application/xml+rss text/javascript application/javascript text/x-js;
        gzip_buffers 16 8k;
        gzip_disable "MSIE [1-6]\.(?!.*SV1)";
        map $http_accept $fhir_suffix {
            default   ".html";
            "application/fhir+json"  ".json";
            "application/fhir+xml"  ".xml";
            "application/json-ld"  ".jsonld";
            "text/turtle"  ".ttl";
            "text/shex"  ".shex";
        }
      nginx_vhosts:
      - listen: "80 default_server"
        server_name: "build.fhir.org"
        root: "/var/www/build.fhir.org"
        extra_parameters: |
            expires 5m;
            include mime.types;
            types {
                application/fhir+json json;
                application/fhir+xml xml;
                application/json json;
                application/xml xml;
                text/plain log;
                text/plain md;
                application/json-ld jsonld;
                text/turtle ttl;
                text/shex shex;
            }
            add_header 'Access-Control-Allow-Origin' '*';
            add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
            add_header 'Access-Control-Allow-Headers' 'DNT,X-CustomHeader,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type';
            add_header Vary Accept;

            try_files $uri $uri$fhir_suffix $uri/index.html   =404;
            location ~ ^/ig/(?<org>[^/]+)\/(?<repo>[^/]+)$ {
                rewrite [^/]$ $uri/ redirect;
            }
            location /ig {
                root /var/www;
                try_files $uri $uri$fhir_suffix $uri/index.html   =404;
            }
```

##roles.yml

```yaml
---
- src: geerlingguy.git
- src: geerlingguy.nginx
- src: geerlingguy.letsencrypt
```


# Additional config

sudo apt-get install python-pip
sudo pip install awscli boto3 requests

## SVN Bridge

    git svn clone http://gforge.hl7.org/svn/fhir/trunk/build -r 2403

```
$ cat /home/fhir_upload/fhir-ci-bridge.sh

#!/bin/bash

cd /home/fhir_upload/fhir-ci-bridge
git svn rebase
git push
```

```
$ git remote -v
origin	git@github_fhir_svn_deploy_key:hl7-fhir/fhir-svn.git (fetch)
origin	git@github_fhir_svn_deploy_key:hl7-fhir/fhir-svn.git (push)
```

```
$ cat ~/.ssh/config 
Host github_fhir_svn_deploy_key
  HostName github.com
  User git
  IdentityFile ~/.ssh/deploy_fhir_svn
```


```cron
* * * * * /home/fhir_upload/fhir-ci-bridge.sh > /dev/null
```

## IG Builder


```sh
$ sudo gem install jekyll
$ sudo gem install jekyll-asciidoc
$ git clone https://github.com/jmandel/fhir-ig-builder
```

```cron
* * * * * cd /home/fhir_upload/fhir-ig-builder && PATH=$PATH:/usr/local/bin ZULIP_API_KEY=my-bot-key ZULIP_EMAIL=ig-build-bot@chat.fhir.org  python publish_local.py
```