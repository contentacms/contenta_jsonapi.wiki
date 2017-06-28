Run the following commands:
```
$ openssl genrsa -out private.key 2048
$ openssl rsa -in private.key -pubout > public.key
```
Save the path to your keys in: `/admin/config/people/simple_oauth`