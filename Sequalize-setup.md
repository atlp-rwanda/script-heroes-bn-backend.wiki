## Sequelize and Sequelize-cli

We are going to use sequlize as our ORM on the API. Set up the migrations and models structure,we will use .sequelizerc file to configure squelize and this file will use squelize cli to setup folder structure. Lets get started.

# 1 Installing cli

The add .sequelizeC file with this commond `touch .sequelize`
Then after run `npx sequelize-cli init`

- This will create the following folders.
config,models,migrations,seeders, 

# 2 Creating first Model (and Migration)

- We will use model:generate command. This command requires two options

-name, Name of the model
-attributes, List of model attributes

Let's create a model named User.

`sequelize model:generate --name User --attributes firstName:string,lastName:string,email:string`

- This will do following
Create a model file user in models folder

# 3 Running Migrations

`sequelize db:migrate`

# 4 Creating First Seed

Let's create a seed file which will add a demo user to our User table.
`sequelize seed:generate --name demo-user`

# 5 Running Seeds

`sequelize db:seed:all`

This will execute that seed file and you will have a demo user inserted into User table.

You can repeat the step 2 up to step 5 for different models, you can also associate the tables.

---


