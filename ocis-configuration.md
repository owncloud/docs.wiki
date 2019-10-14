_I need place to document how to configure and run the different services that make up ocis. Thas is a fast moving target. But since https://github.com/owncloud/ocis has no wiki I figured I'll put this here._ :man_shrugging: 
# TODO
- [ ] use traefik instead of caddy
  - allows reading and dynamically changing the config, based on the running docker containers
  - can bu used with file or kubernetes based config as well
- [ ] introduce a deployment repository that implements all this
  - [ ] use am Makefile to build
    - kopano keys
    - .env file
  - [ ] use docker-compose instead of plain docker
    - leverage .env file to customize hostnames
- [ ] document how to develop in containers using vscode server: https://code.visualstudio.com/docs/remote/containers
  - allows replacing one of the containers with a development version that a vs code client instance can attach to

# reva
## Empty config
Lets see what happens when reva is started with an empty config file
```json
$ cmd/revad/revad -c empty.toml -p empty.pid  
{"level":"warn","pid":6593,"pkg":"grace","error":"os: process already finished","time":"2019-10-11T10:28:11+02:00","caller":"/home/jfd/Repositories/reva/cmd/revad/grace/grace.go:165","message":"error sending zero kill signal to current process"}
{"level":"info","pid":6593,"pkg":"grace","time":"2019-10-11T10:28:11+02:00","caller":"/home/jfd/Repositories/reva/cmd/revad/grace/grace.go:183","message":"pidfile written to minimal.pid"}
{"level":"info","pid":6593,"time":"2019-10-11T10:28:11+02:00","caller":"/home/jfd/Repositories/reva/cmd/revad/main.go:90","message":"version= commit=2f9d640 branch=feature/tus go_version=go1.13.1 build_date=2019-10-10T20:08:05+0200 build_platform=linux/amd64"}
{"level":"info","pid":6593,"time":"2019-10-11T10:28:11+02:00","caller":"/home/jfd/Repositories/reva/cmd/revad/main.go:91","message":"running on 4 cpus"}
{"level":"info","pid":6593,"pkg":"httpserver","time":"2019-10-11T10:28:11+02:00","caller":"/home/jfd/Repositories/reva/cmd/revad/httpserver/httpserver.go:134","message":"http server listening at tcp:0.0.0.0:9998"}
{"level":"info","pid":6593,"pkg":"grpcserver","time":"2019-10-11T10:28:11+02:00","caller":"/home/jfd/Repositories/reva/cmd/revad/grpcserver/grpcserver.go:141","message":"grpc server listening at tcp:0.0.0.0:9999"}
```
By default reva starts to listen on 9998 for HTTP requests and on 9999 for GRPC requests.

and if we curl the server:
```
$ curl http://localhost:9998/
{"level":"info","pid":6593,"pkg":"httpserver","time":"2019-10-11T10:28:17+02:00","caller":"/home/jfd/Repositories/reva/cmd/revad/httpserver/httpserver.go:269","message":"http routing: head= tail=/ svc=not-found"}
{"level":"warn","pid":6593,"pkg":"httpserver","traceid":"eabc73605001e288dfea57dd5ddecdf5","host":"::1","method":"GET","uri":"/","url":"/","proto":"HTTP/1.1","status":404,"size":0,"start":"11/Oct/2019:10:28:17 +0200","end":"11/Oct/2019:10:28:17 +0200","time_ns":75695,"time":"2019-10-11T10:28:17+02:00","caller":"/home/jfd/Repositories/reva/cmd/revad/svcs/httpsvcs/handlers/log/log.go:112","message":"http"}
```
Hm, two entries? The first is logged to diagnose routing requests. The second is the actual request.
- [ ] TODO change loglevel of rouing to debug

In any case there is no service that would handle requests, so this is fine. A server doing nothing.

## Hello world config
Minimal, not in lines of config, but in what reva does to get a "Hello World!":
```
[core]
# limit to one core
max_cpus = "1"
# no need to listen to grpc requests
disable_grpc = true

[log]
# print colored console output for humans instead of json
mode = "console"

[http]
#listen on localhost only
address = "127.0.0.1:9998"
# run the helloworldsvc
enabled_services = ["helloworldsvc"]
```

If we run it now we get
```
$ cmd/revad/revad -c my/hello.toml -p hello.pid
10:47AM WRN cmd/revad/grace/grace.go:174 > error reading pidfile pid=19080 pkg=grace
10:47AM INF cmd/revad/grace/grace.go:183 > pidfile written to hello.pid pid=19080 pkg=grace
10:47AM INF cmd/revad/main.go:90 > version= commit=2f9d640 branch=feature/tus go_version=go1.13.1 build_date=2019-10-10T20:08:05+0200 build_platform=linux/amd64 pid=19080
10:47AM INF cmd/revad/main.go:91 > running on 1 cpus pid=19080
10:47AM INF cmd/revad/httpserver/httpserver.go:233 > http service enabled: helloworldsvc@/ pid=19080 pkg=httpserver
10:47AM INF cmd/revad/httpserver/httpserver.go:134 > http server listening at tcp:127.0.0.1:9998 pid=19080 pkg=httpserver
```
ok, slightly less stuff going on.

What if we curl?
```
$ curl http://localhost:9998/                  
Hello World!
```
Nice! And reva logs this:
```
10:50AM INF cmd/revad/httpserver/httpserver.go:256 > http routing: head= tail=/ svc= pid=19080 pkg=httpserver
10:50AM INF cmd/revad/svcs/httpsvcs/helloworldsvc/helloworldsvc.go:68 > error writing response pid=19080 pkg=httpserver traceid=7ba5a12bbf5b97cf145c56f8534b84e0
10:50AM INF cmd/revad/svcs/httpsvcs/handlers/log/log.go:112 > http end="11/Oct/2019:10:50:37 +0200" host=127.0.0.1 method=GET pid=19080 pkg=httpserver proto=HTTP/1.1 size=12 start="11/Oct/2019:10:50:37 +0200" status=200 time_ns=107622 traceid=7ba5a12bbf5b97cf145c56f8534b84e0 uri=/ url=/
```
1. routing
2. TODO get that `error writing response` sorted out ... the helloworld svc needlessly always logs this, even if err is nil... PR welcome
3. the request

## Authentication
Let us put a basic authentication in front of the helloworldsvc and move it to a different endpoint ... `/hello`:
```
[core]
# limit to one core
max_cpus = "1"
# now we need to listen to grpc requests because the auth service is using it
#disable_grpc = true

[log]
# print colored console output for humans instead of json
mode = "console"

[http]
#listen on all hosts only
address = "0.0.0.0:9998"
# run the helloworldsvc
enabled_services = ["helloworldsvc"]
# run requests through an authentication middleware
enabled_middlewares = ["auth"]

[http.services.helloworldsvc]
# let us put hello to another prefix
prefix = "hello"

[http.middlewares.auth]
# The actual authentication is implemented in a separate service.
# We are going to connect to the local instance
gatewaysvc = "127.0.0.1:9999"
# Read the credentials from the Basic auth header
credential_strategy = "basic"
# TODO explain why the token stuff is used
token_strategy = "header"
token_manager = "jwt"
token_writer = "header"

[http.middlewares.auth.token_managers.jwt]
secret = "supersecret"
[http.middlewares.auth.token_strategies.header]
header = "X-Access-Token"
[http.middlewares.auth.token_writers.header]
header = "X-Access-Token"

[grpc]
address = "127.0.0.1:9999"
# start an authsvc
enabled_services = ["authsvc"]

[grpc.services.authsvc]
token_manager = "jwt"
# use a set of built in demo users
auth_manager = "demo"
user_manager = "demo"

[grpc.services.authsvc.token_managers.jwt]
secret = "supersecret"
```
Ok ... I see things are getting more complicated. Let's run this. The curl result lets us better examin why we set all the token strategy/manager/header stuff.
```
$ cmd/revad/revad -c my/auth-basic-demo.toml -p revad.pid
11:46AM WRN cmd/revad/grace/grace.go:174 > error reading pidfile pid=28881 pkg=grace
11:46AM INF cmd/revad/grace/grace.go:183 > pidfile written to revad.pid pid=28881 pkg=grace
11:46AM INF cmd/revad/main.go:90 > version= commit=2f9d640 branch=feature/tus go_version=go1.13.1 build_date=2019-10-10T20:08:05+0200 build_platform=linux/amd64 pid=28881
11:46AM INF cmd/revad/main.go:91 > running on 1 cpus pid=28881
11:46AM INF cmd/revad/httpserver/httpserver.go:233 > http service enabled: helloworldsvc@/hello pid=28881 pkg=httpserver
11:46AM INF cmd/revad/httpserver/httpserver.go:212 > http middleware enabled: auth pid=28881 pkg=httpserver
11:46AM INF cmd/revad/httpserver/httpserver.go:281 > chainning http middleware auth with priority  100 pid=28881 pkg=httpserver
11:46AM INF cmd/revad/httpserver/httpserver.go:134 > http server listening at tcp:0.0.0.0:9998 pid=28881 pkg=httpserver
11:46AM INF cmd/revad/grpcserver/grpcserver.go:177 > grpc service enabled: authsvc pid=28881 pkg=grpcserver
11:46AM INF cmd/revad/grpcserver/grpcserver.go:141 > grpc server listening at tcp:127.0.0.1:9999 pid=28881 pkg=grpcserver
11:46AM WRN cmd/revad/svcs/httpsvcs/handlers/auth/auth.go:155 > core access token not set pid=28881 pkg=httpserver traceid=56962a24fe10e2dcf1df86ec7a32918a
11:46AM INF cmd/revad/svcs/grpcsvcs/authsvc/authsvc.go:170 > user einstein authenticated pid=28881 pkg=grpcserver traceid=56962a24fe10e2dcf1df86ec7a32918a
11:46AM INF cmd/revad/svcs/grpcsvcs/interceptors/log/log.go:69 > unary code=OK end="11/Oct/2019:11:46:58 +0200" from=tcp://127.0.0.1:34014 pid=28881 pkg=grpcserver start="11/Oct/2019:11:46:58 +0200" time_ns=223564 traceid=56962a24fe10e2dcf1df86ec7a32918a uri=/cs3.authv0alpha.AuthService/GenerateAccessToken user-agent=grpc-go/1.23.0
11:46AM INF cmd/revad/svcs/httpsvcs/handlers/auth/auth.go:187 > core access token generated pid=28881 pkg=httpserver traceid=56962a24fe10e2dcf1df86ec7a32918a
11:46AM INF cmd/revad/httpserver/httpserver.go:256 > http routing: head=hello tail=/ svc=hello pid=28881 pkg=httpserver
11:46AM INF cmd/revad/svcs/httpsvcs/helloworldsvc/helloworldsvc.go:68 > error writing response pid=28881 pkg=httpserver traceid=56962a24fe10e2dcf1df86ec7a32918a
11:46AM INF cmd/revad/svcs/httpsvcs/handlers/log/log.go:112 > http end="11/Oct/2019:11:46:58 +0200" host=::1 method=GET pid=28881 pkg=httpserver proto=HTTP/1.1 size=12 start="11/Oct/2019:11:46:58 +0200" status=200 time_ns=1471402 traceid=56962a24fe10e2dcf1df86ec7a32918a uri=/hello url=/hello
```

Now need to send credentials:
```
curl http://localhost:9998/hello -v -u einstein:relativity
*   Trying ::1:9998...
* TCP_NODELAY set
* Connected to localhost (::1) port 9998 (#0)
* Server auth using Basic with user 'einstein'
> GET / HTTP/1.1
> Host: localhost:9998
> Authorization: Basic ZWluc3RlaW46cmVsYXRpdml0eQ==
> User-Agent: curl/7.66.0
> Accept: */*
> 
* Mark bundle as not supporting multiuse
< HTTP/1.1 200 OK
< X-Access-Token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdWQiOiJyZXZhIiwiZXhwIjoxNTcwNzg5Nzg5LCJpYXQiOjE1NzA3ODYxODksImlzcyI6Imh0dHA6Ly9sb2NhbGhvc3Q6OTk5OCIsInVzZXIiOnsiaWQiOnsiaWRwIjoiaHR0cDovL2xvY2FsaG9zdDo5OTk4Iiwib3BhcXVlX2lkIjoiNGM1MTBhZGEtYzg2Yi00ODE1LTg4MjAtNDJjZGY4MmMzZDUxIn0sInVzZXJuYW1lIjoiZWluc3RlaW4iLCJtYWlsIjoiZWluc3RlaW5AZXhhbXBsZS5vcmciLCJkaXNwbGF5X25hbWUiOiJBbGJlcnQgRWluc3RlaW4iLCJncm91cHMiOlsic2FpbGluZy1sb3ZlcnMiLCJ2aW9saW4taGF0ZXJzIiwicGh5c2ljcy1sb3ZlcnMiXX19.YoPsbXI18hjmdazc9XWA7UYDRfkkHk2c-cJ66ijSKB4
< Date: Fri, 11 Oct 2019 09:29:49 GMT
< Content-Length: 12
< Content-Type: text/plain; charset=utf-8
< 
* Connection #0 to host localhost left intact
Hello World!
```
:man_cartwheeling:  

As you can see the response contains an `X-Access-Token` in JWT format. Going back to the reva config you will be able to spot where we configured this. This header can now also be used to authenticate subsequent requests:

```
curl http://localhost:9998/hello -v -H 'X-Access-Token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdWQiOiJyZXZhIiwiZXhwIjoxNTcwNzg5Nzg5LCJpYXQiOjE1NzA3ODYxODksImlzcyI6Imh0dHA6Ly9sb2NhbGhvc3Q6OTk5OCIsInVzZXIiOnsiaWQiOnsiaWRwIjoiaHR0cDovL2xvY2FsaG9zdDo5OTk4Iiwib3BhcXVlX2lkIjoiNGM1MTBhZGEtYzg2Yi00ODE1LTg4MjAtNDJjZGY4MmMzZDUxIn0sInVzZXJuYW1lIjoiZWluc3RlaW4iLCJtYWlsIjoiZWluc3RlaW5AZXhhbXBsZS5vcmciLCJkaXNwbGF5X25hbWUiOiJBbGJlcnQgRWluc3RlaW4iLCJncm91cHMiOlsic2FpbGluZy1sb3ZlcnMiLCJ2aW9saW4taGF0ZXJzIiwicGh5c2ljcy1sb3ZlcnMiXX19.YoPsbXI18hjmdazc9XWA7UYDRfkkHk2c-cJ66ijSKB4'
*   Trying ::1:9998...
* TCP_NODELAY set
* Connected to localhost (::1) port 9998 (#0)
> GET / HTTP/1.1
> Host: localhost:9998
> User-Agent: curl/7.66.0
> Accept: */*
> X-Access-Token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdWQiOiJyZXZhIiwiZXhwIjoxNTcwNzg5Nzg5LCJpYXQiOjE1NzA3ODYxODksImlzcyI6Imh0dHA6Ly9sb2NhbGhvc3Q6OTk5OCIsInVzZXIiOnsiaWQiOnsiaWRwIjoiaHR0cDovL2xvY2FsaG9zdDo5OTk4Iiwib3BhcXVlX2lkIjoiNGM1MTBhZGEtYzg2Yi00ODE1LTg4MjAtNDJjZGY4MmMzZDUxIn0sInVzZXJuYW1lIjoiZWluc3RlaW4iLCJtYWlsIjoiZWluc3RlaW5AZXhhbXBsZS5vcmciLCJkaXNwbGF5X25hbWUiOiJBbGJlcnQgRWluc3RlaW4iLCJncm91cHMiOlsic2FpbGluZy1sb3ZlcnMiLCJ2aW9saW4taGF0ZXJzIiwicGh5c2ljcy1sb3ZlcnMiXX19.YoPsbXI18hjmdazc9XWA7UYDRfkkHk2c-cJ66ijSKB4
> 
* Mark bundle as not supporting multiuse
< HTTP/1.1 200 OK
< Date: Fri, 11 Oct 2019 09:34:54 GMT
< Content-Length: 12
< Content-Type: text/plain; charset=utf-8
< 
* Connection #0 to host localhost left intact
Hello World!
```
It saves us communicating with other backend services. Now there are some security concerns with this. The JWT exposes a lot of information:
```
"aud": "reva",
  "exp": 1570789789,
  "iat": 1570786189,
  "iss": "http://localhost:9998",
  "user": {
    "id": {
      "idp": "http://localhost:9998",
      "opaque_id": "4c510ada-c86b-4815-8820-42cdf82c3d51"
    },
    "username": "einstein",
    "mail": "einstein@example.org",
    "display_name": "Albert Einstein",
    "groups": [
      "sailing-lovers",
      "violin-haters",
      "physics-lovers"
    ]
  }
}
```
OpenID Connect for that reason recomments using an opaqe Bearer token instead of a JWT. But setting it up is a little more complicated.

## OpenID Connect auth

First of all, OpenID Connect is a protocol that delegates authentication to an external identity provider. While reva has a built in minimal, insecure openid connect provider for development, here, I want to focus on how to set up Kopano Konnectd with reva & phoenix:

1. set up an open ldap server as a common user backend
2. set up kopano konnectd as as an OIDC Identity Provider
3. set up a reverse proxy to add https (in Openid COnnect an [Issuer Identifier (iss)](https://openid.net/specs/openid-connect-core-1_0.html#IssuerIdentifier) MUST start with `https`)
4. set up reva to use oidc auth
5. set up phoenix to use the IdP and a local reva instance

### OpenLDAP

First a set of demo users in ldif format:

```
$ cat demo.ldif
# extended LDIF
#
# LDAPv3
# base <dc=example,dc=org> with scope subtree
# filter: (objectclass=*)
# requesting: ALL
#

# people, example.org
dn: ou=people,dc=example,dc=org
objectClass: organizationalUnit
ou: people

# groups, example.org
dn: ou=groups,dc=example,dc=org
objectClass: organizationalUnit
ou: groups

# einstein, people, example.org
dn: uid=einstein,ou=people,dc=example,dc=org
objectClass: inetOrgPerson
cn: Albert Einstein
sn: Einstein
uid: einstein
userPassword: relativity
mail: einstein@example.org

# marie, people, example.org
dn: uid=marie,ou=people,dc=example,dc=org
objectClass: inetOrgPerson
cn: Marie Curie
sn: Curie
uid: marie
userPassword: radioactivity
mail: marie@example.org

# richard, people, example.org
dn: uid=richard,ou=people,dc=example,dc=org
objectClass: inetOrgPerson
cn: Richard Feynman
sn: Feynman
uid: richard
userPassword: superfluidity
mail: richard@example.org

# physics-lovers, groups, example.org
dn: cn=physics-lovers,ou=groups,dc=example,dc=org
objectClass: groupOfNames
member: uid=einstein,ou=people,dc=example,dc=org
member: uid=marie,ou=people,dc=example,dc=org
member: uid=richard,ou=people,dc=example,dc=org
description: group of physics lovers
cn: physics-lovers

# sailing-lovers, groups, example.org
dn: cn=sailing-lovers,ou=groups,dc=example,dc=org
objectClass: groupOfNames
member: uid=einstein,ou=people,dc=example,dc=org
description: group of sailing lovers
cn: sailing-lovers

# violin-haters, groups, example.org
dn: cn=violin-haters,ou=groups,dc=example,dc=org
objectClass: groupOfNames
member: uid=einstein,ou=people,dc=example,dc=org
description: group of violin haters
cn: violin-haters

# radium-lovers, groups, example.org
dn: cn=radium-lovers,ou=groups,dc=example,dc=org
objectClass: groupOfNames
member: uid=marie,ou=people,dc=example,dc=org
description: group of radium lovers
cn: radium-lovers

# polonium-lovers, groups, example.org
dn: cn=polonium-lovers,ou=groups,dc=example,dc=org
objectClass: groupOfNames
member: uid=marie,ou=people,dc=example,dc=org
description: group of polonium lovers
cn: polonium-lovers

# quantum-lovers, groups, example.org
dn: cn=quantum-lovers,ou=groups,dc=example,dc=org
objectClass: groupOfNames
member: uid=richard,ou=people,dc=example,dc=org
description: group of quantum lovers
cn: quantum-lovers

# philosophy-haters, groups, example.org
dn: cn=philosophy-haters,ou=groups,dc=example,dc=org
objectClass: groupOfNames
member: uid=richard,ou=people,dc=example,dc=org
description: group of philosophy haters
cn: philosophy-haters
```

Let us start an ldap server with this ldif using docker:
```
$ docker run \
  --env LDAP_ADMIN_PASSWORD="ldap-secret" \
  -p 389:389 \
  -p 636:636 \
  --name ocis-openldap \
  --volume $PWD/demo.ldif:/container/service/slapd/assets/config/bootstrap/ldif/custom/50-demo.ldif \
 osixia/openldap --copy-service --loglevel debug
```

double check it works:
```
ldapsearch -x -H ldap://localhost -b ou=people,dc=example,dc=org -D "cn=admin,dc=example,dc=org" -w ldap-secret
...
you should see the three users
```

If you need to get rid of it `docker rm ocis-openldap-container` is your friend.

### setting up a Kopano Konnectd
Now we need a Kopano Konnectd service that uses this openldap server. We need a fow files, so let us bundle them in a subdir:
```
$ mkdir kopano
$ openssl rand -out kopano/konnectd-encryption.key 32
$ openssl genpkey -algorithm RSA -out kopano/konnectd-tokens-signing-key.pem -pkeyopt rsa_keygen_bits:4096
```
also we need a client configuration:
```
$ cat kopano/konnectd-identifier-registration.yaml
---

# OpenID Connect client registry.
clients:
  - id: phoenix
    name: phoenix
    trusted: yes
    secret: phoenix-secret
    application_type: web
    insecure: yes
    redirect_uris:
       - http://localhost:8300/oidc-callback.html
    origins:
       - http://localhost:8300

  - id: reva
    name: reva
    trusted: yes
    secret: reva-secret
    application_type: web
    insecure: yes

```
That is a yaml file, so the three dashes at the top are important.

Now, see if we can run it like this:
```
docker run \           
  --env LDAP_URI="ldap://ocis-openldap:389" \
  --env LDAP_BINDDN="cn=admin,dc=example,dc=org" \
  --env LDAP_BINDPW="ldap-secret" \
  --env LDAP_BASEDN="dc=example,dc=org" \
  --env LDAP_SCOPE="sub" \
  --env LDAP_LOGIN_ATTRIBUTE="uid" \
  --env LDAP_EMAIL_ATTRIBUTE="mail" \
  --env LDAP_NAME_ATTRIBUTE="cn" \
  --env LDAP_FILTER="(objectClass=*)" \
  --env IDENTIFIER_REGISTRATION_CONF="/etc/kopano/konnectd-identifier-registration.yaml" \
  --publish 127.0.0.1:8777:8777 \
  --name ocis-konnectd \
  --volume $PWD/kopano/konnectd-identifier-registration.yaml:/etc/kopano/konnectd-identifier-registration.yaml:ro \
  --volume $PWD/kopano/konnectd-tokens-signing-key.pem:/run/secrets/konnectd_signing_private_key:ro \
  --volume $PWD/kopano/konnectd-encryption.key:/run/secrets/konnectd_encryption_secret:ro \
  kopano/konnectd:latest \
  serve --iss=https://localhost:8777 --log-level debug kc
```

Remember I said iss needs to be https ... we need a reverse proxy infront of konnectd.

### Reverse proxy for https
To configure caddy we need a Caddyfile:
```
$ cat Caddyfile 
localhost:8778 {
 errors stderr
 log stdout

 tls self_signed

 # konnect oidc
 proxy /.well-known/openid-configuration ocis-konnectd:8777
 proxy /konnect/v1/jwks.json ocis-konnectd:8777
 proxy /konnect/v1/token ocis-konnectd:8777
 proxy /konnect/v1/userinfo ocis-konnectd:8777
 proxy /konnect/v1/static ocis-konnectd:8777
 proxy /konnect/v1/session ocis-konnectd:8777

 # konnect identifier login area
 proxy /signin/ ocis-konnectd:8777 {
  transparent
 }

}
```

Then we can start it with
```
$ docker run \        
  -p 8778:8778 \
  --name ocis-caddy \
  --volume $PWD/Caddyfile:/etc/Caddyfile \
  abiosoft/caddy:no-stats
```

But, of course, now all the containers dont know about each other. If we try 
```
$ curl https://localhost:8778/.well-known/openid-configuration -k
502 Bad Gateway
```

And caddy will log
```
172.17.0.1 - - [11/Oct/2019:14:37:39 +0000] "GET /.well-known/openid-configuration HTTP/2.0" 502 16
11/Oct/2019:14:37:39 +0000 [ERROR 502 /.well-known/openid-configuration] dial tcp: lookup oidc-konnectd on 192.168.1.1:53: no such host
```

### setup the network
Now would be a good time to move to docker-compose, but I'll walk you through this manually, so you can see what is happening. The containers currently dont know about each other. In order to let them talk to each other, we first have to create a docker network:
```
$ docker network create ocis
```
Then we have to stop and rm the ocis containers because we need to add a network. First stop them all:
```
$ docker stop ocis-caddy 
$ docker stop ocis-konnectd 
$ docker stop ocis-openldap
```
Make sure to get rid of them
```
$ docker rm ocis-caddy 
$ docker rm ocis-konnectd 
$ docker rm ocis-openldap
```
Now we restart them with the correct network (use saparate terminals to see what is going on):
OpenLDAP
```
$ docker run \
  --env LDAP_ADMIN_PASSWORD="ldap-secret" \
  -p 389:389 \
  -p 636:636 \
  --name ocis-openldap \
  --network ocis \
  --volume $PWD/demo.ldif:/container/service/slapd/assets/config/bootstrap/ldif/custom/50-demo.ldif \
 osixia/openldap --copy-service --loglevel debug
```
Konnectd
```
$ docker run \
  --env LDAP_URI="ldap://ocis-openldap:389" \
  --env LDAP_BINDDN="cn=admin,dc=example,dc=org" \
  --env LDAP_BINDPW="ldap-secret" \
  --env LDAP_BASEDN="dc=example,dc=org" \
  --env LDAP_SCOPE="sub" \
  --env LDAP_LOGIN_ATTRIBUTE="uid" \
  --env LDAP_EMAIL_ATTRIBUTE="mail" \
  --env LDAP_NAME_ATTRIBUTE="cn" \
  --env LDAP_FILTER="(objectClass=*)" \
  --env IDENTIFIER_REGISTRATION_CONF="/etc/kopano/konnectd-identifier-registration.yaml" \
  --publish 127.0.0.1:8777:8777 \
  --network ocis \
  --name ocis-konnectd \
  --volume $PWD/kopano/konnectd-identifier-registration.yaml:/etc/kopano/konnectd-identifier-registration.yaml:ro \
  --volume $PWD/kopano/konnectd-tokens-signing-key.pem:/run/secrets/konnectd_signing_private_key:ro \
  --volume $PWD/kopano/konnectd-encryption.key:/run/secrets/konnectd_encryption_secret:ro \
  kopano/konnectd:latest \
  serve --iss=https://localhost:8777 --log-level debug kc
```
Caddy
```
$ docker run \
  -p 8778:8778 \
  --network ocis \
  --name ocis-caddy \
  --volume $PWD/Caddyfile:/etc/Caddyfile \
  abiosoft/caddy:no-stats
```

Now the hosts should be able to find each other and a
```
$ curl https://localhost:8778/.well-known/openid-configuration -v -k
```
will give us the oidc configuration of konnectd

### reva & oidc
TODO polish

Gateway
```
# This goo.toml config file will start a reva frontent gateway (g) that:
# - authenticates user using openid connect (o) auth
# - stores files with the owncloud (o) storage driver

[core]
max_cpus = "2"
#tracing_enabled = true

[log]
level = "debug"
mode = "console"

# What http services should be started?

[http]
network = "tcp"
address = "0.0.0.0:9998"
enabled_services = [
    "appregistrysvc",
    "ocdavsvc",
    "ocssvc",
    "datasvc",
    "preferencessvc",
    "prometheussvc",
]
enabled_middlewares = ["cors", "auth"]

# HTTP middlewares

[http.middlewares.auth]
priority = 100
# directly talk to the backend for authentication to save a grpc request
gatewaysvc = "0.0.0.0:10008"
credential_strategy = "oidc"
token_strategy = "header"
token_writer = "header"
token_manager = "jwt"
skip_methods = [
    "/status.php",
    "/metrics"
]

[http.middlewares.auth.token_managers.jwt]
secret = "jwt-secret"

[http.middlewares.auth.token_strategies.header]
header = "X-Access-Token"
[http.middlewares.auth.token_writers.header]
header = "X-Access-Token"

[http.middlewares.cors]
priority = 200
allowed_origins = ["*"]
allow_credentials = true
allowed_methods = ["OPTIONS", "GET", "PUT", "POST", "DELETE", "MKCOL", "PROPFIND", "PROPPATCH", "MOVE", "COPY", "REPORT", "SEARCH"]
allowed_headers = ["Origin", "Accept", "Content-Type", "X-Requested-With", "Authorization", "Ocs-Apirequest", "If-None-Match"]
options_passthrough = true

# HTTP services

[http.services.appregistrysvc]
prefix = "appregistry"
gatewaysvc = "localhost:9999"

[http.services.preferencessvc]
prefix = "preferences"
gatewaysvc = "localhost:9999"

[http.services.iframeuisvc]
prefix = "iframe"

[http.services.webuisvc]
prefix = "ui"

[http.services.ocdavsvc]
prefix = ""
gatewaysvc = "localhost:9999"
chunk_folder = "/var/tmp/owncloud/chunks"

[http.services.ocssvc]
prefix = "ocs"
gatewaysvc = "localhost:9999"
# the list of share recipients is taken fro the user.json file
user_manager = "json"

[http.services.ocssvc.user_managers.json]
users = "/data/users.json"

[http.services.ocssvc.config]
version = "1.8"
website = "nexus"
host = "https://localhost:9998"
contact = "admin@localhost"
ssl = "true"
[http.services.ocssvc.capabilities.capabilities.core]
poll_interval = 60
webdav_root = "remote.php/webdav"
[http.services.ocssvc.capabilities.capabilities.core.status]
installed = true
maintenance = false
needsDbUpgrade = false
version = "10.0.9.5"
versionstring = "10.0.9"
edition = "community"
productname = "reva"
hostname = ""
[http.services.ocssvc.capabilities.capabilities.checksums]
supported_types = ["SHA256"]
preferred_upload_type = "SHA256"
[http.services.ocssvc.capabilities.capabilities.files]
private_links = true
bigfilechunking = true
blacklisted_files = ["foo"]
undelete = true
versioning = true
[http.services.ocssvc.capabilities.capabilities.dav]
chunking = "1.0"
trashbin = "1.0"
reports = ["custom"]

[http.services.ocssvc.capabilities.capabilities.files_sharing]
api_enabled = true
resharing = true
group_sharing = true
auto_accept_share = true
share_with_group_members_only = true
share_with_membership_groups_only = true
default_permissions = 22
search_min_length = 3
[http.services.ocssvc.capabilities.capabilities.files_sharing.public]
enabled = true
send_mail = true
social_share = true
upload = true
multiple = true
supports_upload_only = true
[http.services.ocssvc.capabilities.capabilities.files_sharing.public.password]
enforced = true
[http.services.ocssvc.capabilities.capabilities.files_sharing.public.password.enforced_for]
read_only = true
read_write = true
upload_only = true
[http.services.ocssvc.capabilities.capabilities.files_sharing.public.expire_date]
enabled = true
[http.services.ocssvc.capabilities.capabilities.files_sharing.user]
send_mail = true
[http.services.ocssvc.capabilities.capabilities.files_sharing.user_enumeration]
enabled = true
group_members_only = true
[http.services.ocssvc.capabilities.capabilities.files_sharing.federation]
outgoing = true
incoming = true
[http.services.ocssvc.capabilities.capabilities.notifications]
endpoints = ["foo"]
#endpoints = ["list", "get", "delete"]
[http.services.ocssvc.capabilities.version]
edition = "nexus"
major = 10
minor = 0
micro = 11
string = "10.0.11"

[http.services.datasvc]
driver = "owncloud"
prefix = "data"
temp_folder = "/var/tmp/"

[http.services.datasvc.drivers.owncloud]
datadirectory = "/data"

# also start the grpc gateway for other cs3 services so we have one frontend process

[grpc]
network = "tcp"
address = "0.0.0.0:10008"
enabled_services = ["authsvc", "gatewaysvc"]

[grpc.services.gatewaysvc]
storageregistrysvc = "localhost:9999"
authsvc = ""
usershareprovidersvc = "localhost:9999"
appregistrysvc = "localhost:9999"
preferencessvc = "localhost:9999"
commit_share_to_storage_grant = true
commit_share_to_storage_ref = true


# Order and configuration of grpc interceptors 

# GRPC interceptors

[grpc.interceptors.auth]
# keys for grpc metadata are always lowercase, so interceptors headers need to use lowercase.
token_manager = "jwt"
# GenerateAccessToken contains the credentials in the payload. Skip auth, otherwise services cannot obtain a token.
skip_methods = ["/cs3.authv0alpha.AuthService/GenerateAccessToken", "/cs3.authv0alpha.AuthService/WhoAmI"]

[grpc.interceptors.auth.token_managers.jwt]
secret = "jwt-secret"

# GRPC services

## The authentication service

[grpc.services.authsvc]
token_manager = "jwt"
# users are authorized by checking their password matches the one in the users.json file
auth_manager = "oidc"
# user info is read from the user.json file
user_manager = "oidc"

[grpc.services.authsvc.auth_managers.oidc]
provider = "https://localhost:8778"
insecure = true
audience = "phoenix"
# the client credentials for the token introspection beckchannel
client_id = "reva"
client_secret = "reva-secret"

[grpc.services.authsvc.token_managers.jwt]
secret = "jwt-secret"
```

Backend:
```
# This b-o.toml config file will start a reva grpc service backend (b) that:
# - does no authentication (-) but trusts jwt tokens
# - stores files with the owncloud (o) storage driver

[core]
max_cpus = "2"
#tracing_enabled = true
disable_http = true

[log]
level = "debug"
mode = "console"
#output = "./b-o.log"

# What grpc services  should be started?

[grpc]
network = "tcp"
address = "0.0.0.0:9999"
enabled_services = ["storageprovidersvc", "storageregistrysvc", "usershareprovidersvc"]
enabled_interceptors = ["auth"]

# Order and configuration of grpc interceptors 

# GRPC interceptors

[grpc.interceptors.auth]
# keys for grpc metadata are always lowercase, so interceptors headers need to use lowercase.
token_manager = "jwt"

[grpc.interceptors.auth.token_managers.jwt]
secret = "jwt-secret"


# GRPC services

## The storage registry service

[grpc.services.storageregistrysvc]
driver = "static"

[grpc.services.storageregistrysvc.drivers.static.rules]
"/" = "localhost:9999"
"123e4567-e89b-12d3-a456-426655440000" = "localhost:9999"

## The storage provider service

[grpc.services.storageprovidersvc]
driver = "owncloud"
mount_path = "/"
mount_id = "123e4567-e89b-12d3-a456-426655440000"
data_server_url = "http://127.0.0.1:9998/data"

[grpc.services.storageprovidersvc.available_checksums]
md5   = 100
unset = 1000

[grpc.services.storageprovidersvc.drivers.owncloud]
datadirectory = "/data"

## The user share provider service

[grpc.services.usershareprovidersvc]
driver = "memory"
```

### phoenix
TODO
```
cat config.json 
{
    "server": "http://localhost:9998",
    "theme": "owncloud",
    "version": "0.1.0",
    "openIdConnect": {
      "authority": "https://localhost:8778",
      "client_id": "phoenix",
      "client_secret": "phoenix-secret",
      "response_type": "id_token token",
      "scope": "openid profile email"
    },
    "apps": [
      "files",
      "markdown-editor",
      "pdf-viewer"
    ]
  }
```
run with
```
./ocis-phoenix-testing-linux-amd64 server --http-addr localhost:8300 --config-file config.json 
--log-level debug
```
browse to `http://localhost:8300` to get started