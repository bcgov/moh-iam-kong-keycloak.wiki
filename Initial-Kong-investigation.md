# Investigation notes

These are the notes from a sprint task. The information in this document may be outdated or wrong, but it's recorded here for reference. It will not be updated.

# Introduction

This a developer introduction to the Kong API gateway in the context of the IAM project. We're interested in using Kong to secure services using Keycloak. We've heard that the Kong API gateway exists as a common BC government service, meaning we think there is a production instance of Kong somewhere that we can register new services with.

The scope of this document is to describe Kong, investigate its availability as a common BC government service, and describe how to set up a local development instance.

# Kong introduction

Kong is an API gateway application. An API gateway is a reverse proxy with extra features, the key one being routing. For example, when a client makes a request, the API gateway decides where to route the request, optionally applying some extra behavior like authentication, throttling, logging, etc.

Reference:

* [API management on Wikipedia](https://en.wikipedia.org/wiki/API_management), see "Gateway" bullet point in the "Components" section.
* [Kong](https://konghq.com/)

# Availability of Kong as a common service

I'm having trouble finding out if the BC government provides an API gateway as a common service, but I have determined that the BCDevExchange does not provide one. Kong is mentioned in the [DevExchange's documentation](https://developer.gov.bc.ca/self-service-tools) because some people are using it, but it's not a platform service. I confirmed this with Olena Mitovska, who is the product director of the DevOps Container Platform for the BC provincial government, and with Jason Leach, who is a BCDevExchange architect. Olena also shared a diagram showing the long term vision for Platform Shared Services, and notably there is no plan to provide an API gateway.

## DataBC API gateway, powered by Kong

We haven't talked to DataBC to get to the bottom of this, but all of the BCDevExchange documentation I've read refers to a "DataBC managed gateway", so if it is a BC government common service, it's either managed by DataBC, or it's managed by someone else with no acknowledgement.

References: 

* "DataBC provides a suite of tools to manage B.C. Government application programming interfaces (APIs).  The tools, including an API gateway..." from the [DataBC API Management Tools documentation](https://www2.gov.bc.ca/gov/content/data/about-data-management/databc/databc-products-services/api-management)
* "DataBC managed gateway" from the [DevExchange tools documentation](https://developer.gov.bc.ca/API-Gateway-(powered-by-Kong-CE))
* "The API Registration Generator (ARGG) provides a means to register an API with the BC Data Catalog and to optionally opt in to the DataBC API gateway" from the [API Registration Guide](https://github.com/bcgov/argg-ui/wiki/API-Registration-Guide)
* "DataBC offers an API gateway for use with APIs owned and managed by the Province of BC" from the [API Developer Guide](https://github.com/bcgov/gwa/wiki/Developer-Guide)
* "If you wish to begin using the API Gateway, log into the BC Data Catalogue and click on the 'Register API button' ... Alternatively, please send an email to data@gov.bc.ca and we can discuss your requirements" from the [API Owner Guide](https://github.com/bcgov/gwa/wiki/API-Owner-Guide)

### Update after conversation with Gateway team

I spoke with Aidan Cope, a technical expert on the DataBC Gateway team. We didn't discuss mandate and ownership, but I learned some useful technical details:

* They do intend it to be a common gateway for any ministry to use. I know this wasn’t doubted, but it was good to hear it from the horse’s mouth.
* It is managed and paid for by DataBC.
* They are currently upgrading to a newer version of Kong, so Aidan encouraged us to use their development environment rather than the current production instance.
* To register a service/API, you fill out an online form. Currently this form goes to a person who then manually configures Kong.
* Because the official Kong OIDC plugin is not available in the community edition, they’ve installed the [Nokia OIDC plugin](https://github.com/nokia/kong-oidc) and [Birkisson's Kong Keycloak OIDC plugin](https://github.com/gbbirkisson/kong-plugin-jwt-keycloak) (Birkisson is just some guy, not a company). Aidan explained that that the Birkisson plug-in has some token introspection capabilities which can be used for authorization.

# Kong's support for OIDC

The community edition of Kong does not have an official OIDC plugin. You need the enterprise edition for that. The community edition does have an OAuth authentication 2.0 plugin available, but it isn't applicable to our use case. 
 
The DevExchange documentation on the DataBC gateway does refer to using the gateway with OIDC, but it doesn't explain explain how. There is a clue though: there's an [OIDC diagram in the docs](https://developer.gov.bc.ca/API-Gateway-(powered-by-Kong-CE)), and I found the source of that diagram on a GitHub page for a third-party Kong OIDC plugin maintained by Nokia (the company). So my guess is that that's what the DataBC gateway uses.

References:

* [Nokia OpenID Connect plugin](https://github.com/nokia/kong-oidc), and tutorials that use it with Keycloak:
    * [Securing APIs with Kong and Keycloak](https://www.jerney.io/secure-apis-kong-keycloak-1/).
    * [Kong / Konga / Keycloak](https://github.com/d4rkstar/kong-konga-keycloak)
* [Official OpenID Connect plugin](https://docs.konghq.com/hub/kong-inc/openid-connect/)
* [Official OAuth 2.0 Authentication plugin](https://docs.konghq.com/hub/kong-inc/oauth2/)

# Testing Kong on a development workstation

To learn about Kong and API gateways, I recommend watching this YouTube video, [API Gateway Pattern & Kong in a Microservices World](https://www.youtube.com/watch?v=OUUiS28hZuw). (It's from 2017 so the demo commands are outdated.)

To kick the tires, I installed Kong locally using Docker.  I followed the [official Docker instructions](https://docs.konghq.com/install/docker/). I ran into a bit of trouble on the "Start Kong" step because I'm running Docker on Windows, so the specified file locations don't exist (e.g. `/dev/stdout`). I simply deleted those options, and it seems to work fine.

What follows are my notes. The official instructions are good enough, but I made a few changes and wanted to record them.

Run Kong (without specifying log file locations):

```
docker run -d --name kong \
     --network=kong-net \
     -e "KONG_DATABASE=postgres" \
     -e "KONG_PG_HOST=kong-database" \
     -e "KONG_PG_USER=kong" \
     -e "KONG_PG_PASSWORD=kong" \
     -e "KONG_CASSANDRA_CONTACT_POINTS=kong-database" \
     -e "KONG_ADMIN_LISTEN=0.0.0.0:8001, 0.0.0.0:8444 ssl" \
     -p 8000:8000 \
     -p 8443:8443 \
     -p 127.0.0.1:8001:8001 \
     -p 127.0.0.1:8444:8444 \
     kong:latest
 ```
 
In the YouTube demo they used httpbin.org instead of mockbin.org, so I decided to try that because it's a simpler service.
 
Create the service:
 ```
 curl --request POST http://localhost:8001/services --data 'name=httpbin' --data 'url=http://httpbin.org'
 ```
 
Create the route:
```
curl -i -X POST --url http://localhost:8001/services/httpbin/routes --data 'hosts[]=example.com'
```

Test the route by making a request: 

```
curl -i -X GET --url http://localhost:8000 --header 'Host: example.com'

curl -i -X GET --url http://localhost:8000/get --header 'Host: example.com'
```

To enable basic auth on the service, add the plugin:

```
curl -X POST http://localhost:8001/services/httpbin/plugins \
    --data "name=basic-auth" \
    --data "config.hide_credentials=true"
```

Add a consumer:

```
curl -d "username=user123" http://localhost:8001/consumers/
```

Add credentials:

```
curl -X POST http://localhost:8001/consumers/28bc17d0-aa3b-41be-a579-756d8ccdc607/basic-auth --data 'username=Aladdin&password=OpenSesame'
```

Test it by making a request without and with credentials:

```
curl -i -X GET --url http://localhost:8000/get --header 'Host: example.com'

curl -i -X GET --url http://localhost:8000/get --header 'Host: example.com' -H 'Authorization: Basic QWxhZGRpbjpPcGVuU2VzYW1l'
```

References:

* [Docker Kong installation instructions](https://docs.konghq.com/install/docker/)
* [Basic Auth plugin](https://docs.konghq.com/hub/kong-inc/basic-auth/)
* [Kong Admin API documentation](https://docs.konghq.com/2.1.x/admin-api/)