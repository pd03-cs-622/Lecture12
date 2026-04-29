# Lecture 12

# Web Services

Web services aka APIs

How companies will provide their services to your app

Components:
- provider
- consumer
- broker (outdated) UDDI?

## Service-Oriented Architecture

Outdated (died like 10 years ago). Shares resources. 

SOAP and WS* standards

Not popular anymore bc its too complicated

## Microservices

Stand-alone application independent from everything else. Deploys independently.

Liberal about protocols (usually REST)

### Example stack design

Too monolithic: everything in the app is one repo (twilio, SES, stripe, etc. all in one app)
- development speed becomes very slow
- build becomes too slow
- one vendor changes their API, then the whole app needs to change
- separate this out!

Pros:
- independently deployable
- independently scalable 

Cons to separating things out:
- KUBERNETES
- Harder to host

"Loosely coupled" independent software
- each has its own CI pipeline
- somewhere between monolith and not

## SOAP web services

Simple object access protocol

Outdated but good to know

XML response

`WSDL` web service description language
- tells client what the web service it can do

## REST services

Representational State Transfer

Session-less, protocol-less

Lightweight

No standard format and schema, very liberal

Uses HTTP protocol structure

# Containers

Issue: everything works locally but doesn't work on someone else's

Why?
- missing files
- library not available in another machine
- env variables not configured

### Example

App is using mysql, redis, rabbitQ

Giving it to someone else... what if rabbitQ doesn't work on their OS? Using different version of SQL?

Build a container!:
- docker run mysql
- docker run redis
- docker run rabbitq

## What is a Container

Small package to put our application in

Deployed somewhere completely different and on its own in host machine

Cons?
- redundant dependency installation
- but the benefits greatly greatly outweight the costs

Pros?
- Portable
- **Isolation**: anything else happening in the OS doesn't matter
- Agility
- Efficiency
- Versioning
- Development speed

## Virtual Machines

simulation of a physical machine on a real physical machine (like a mini OS)

This is like an old approach to the container-idea

Major con: Needs to install the entire OS stack

## Docker Container

**Images**: runnable instance, application artifact, executable by a docker engine

**Engine**: builds and runs and manages container

Contains the very very very basic of an operating system

Docker registry (outdate) & docker hub

Docker hub stores executable images that we can use (not all of them are open for consumers, b2b)

Each container can only use one image, but containers can interact and talk to each other.

### Dockerfile

Create these instructions on how to dockerize your app

## Kubernetes

Managing/orchestrating large number of containers

Too many docker images! docker docker docker

Google introduces kubernetes. It's very complex to manage.

"don't make it a Christmas tree": putting too many features in it, becomes too heavy

Master node > spawns many worker (kubelet) nodes who can handle multiple containers

We're learning for exposure

## OpenShift

Red hat attempt of simplifying kubernetes. its still complicated.
