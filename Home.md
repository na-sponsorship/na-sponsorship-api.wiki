## Dev Setup
### Database
### 1. Install
`brew install postgres@11`

### 2. Initialize
`brew services start postgresql@11`

or start on GUI through [Postgres.app](https://postgresapp.com/downloads.html) (download the version that supports pg v.11)

### 3. Connect
`psql postgres` (-p XXXX to specify a port)

### 4. Create
`CREATE noah_development;`

In your `.env` file, your database should look something like this `DATABASE_URL = postgress://:@localhost:5432/noah_development`. (verify the port number)

 
### 5. Yarn
```
yarn
yarn migrations:run
yarn start:debug
```

----

## Creating an admin user
1. Temporarily disable line to enable creating a user
2. POST request on `localhost:3000/admin/auth/register` with:
```
{
  "username": "paul",
  "password": "test",
  "role": "Admin",
  "firstName": “Paul",
  "lastName": “Kim"
}
```
