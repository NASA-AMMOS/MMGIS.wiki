# Query Tool
## Setting for API application:
Since this application is written in JavaScript by Node.js platform and Express framework, you need to install
the required node modules using the following command:

`npm install`

## Setting for database connection:
In the API application there is file named `.env` for defining configuration for connecting database. This file should be setup as following in the root of the application:

```
DB_HOST=localhost
DB_PORT=5432
DB_NAME=mmgisdb
DB_USER=database user name
DB_PASS=database password
```