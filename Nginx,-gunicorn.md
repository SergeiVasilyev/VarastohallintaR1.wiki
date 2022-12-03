# Setting Up and Installing Nginx and Gunicorn on Ubuntu 


## Installing
[https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-20-04-ru#checking-for-the-gunicorn-socket-file](https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-20-04-ru#checking-for-the-gunicorn-socket-file)

## Use this command to check errors
`sudo tail -F /var/log/nginx/error.log`

## If we get errors: nginx failed (13: Permission denied)
This error occurs when we don't have access to the static folder

Do this commands: 

```
$ sudo -u www-data stat <path to static folder>
> stat: cannot statx '<path to static folder>': Permission denied

sudo gpasswd -a www-data <username>
> Adding user www-data to group <username>
```

[https://stackoverflow.com/questions/25774999/nginx-stat-failed-13-permission-denied](https://stackoverflow.com/questions/25774999/nginx-stat-failed-13-permission-denied)

[https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-20-04](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-20-04)



