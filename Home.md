## CSUN Formula SAE Electric Vehicle Software - Web Sub-Team
[![Build Status](https://travis-ci.org/csunfsae/formulaIO.svg?branch=master)](https://travis-ci.org/csunfsae/formulaIO)


NodeJs based asynchronous server to built receive realtime data from Formula SAE Electric Vehicle sensors.
Grafana serves as the front-end interface to live data data collected on a Postgres DB. 

## Dependencies

>Express - *v 4.16* | NodeJS - *v 10.11*| Socket.io - *v 2*

>:whale:Docker - *v 18.06* | :elephant:PostgreSQL - *v 11* | Grafana  - *v 5.1*

### Local Requirements
#### Docker-CE
[Install Docker CE](https://docs.docker.com/install/)

```bash
# Verify installation is active
systemctl show --property ActiveState docker
```
#### Routes

Web API Server Host: `api.localhost`

Grafana Host: `localhost`

PostgreSql Host: `Localhost:5432`

#### Node

[Download and install Node LTS](https://nodejs.org/en/download/)

#### Yarn

[Install the latest release of Yarn](https://yarnpkg.com/lang/en/docs/install/)