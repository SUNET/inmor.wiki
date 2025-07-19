## Setup a django admin acount

First have the containers up.

```
docker compose up -d
```

Now, we have to setup a django-admin account

```
docker compose exec admin /bin/bash
root@b7055babcfb9:/code# python manage.py createsuperuser
Username (leave blank to use 'root'): kdas
Email address: 
Password: 
Password (again): 
Superuser created successfully.
```

Next login to admin account to create initial TrustMarkType

Login to http://localhost:8000/admin/login

Next add a TrustMarkType say `https://sunet.se/does_not_exist_trustmark`.

## API(s)

### List of given TrustMarks

```
curl 'http://localhost:8080/trust_marked_list?trust_mark_type=https://sunet.se/does_not_exist_trustmark'
```


