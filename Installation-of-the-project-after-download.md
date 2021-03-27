## Step 1
Run the command on project directory
`composer install`
## Step2
Run the command on project directory
`npm install`
## Step3
Run the command on project directory
`npm run dev`
## Step4
`Copy .env file command on directory`
`copy .env.example .env`

## Step5
After copy .env file run the command for generate key

`php artisan key:generate`

## Step6
Create a database and import .SQL file into database

## Step7

Open .env file and set the database name on line 13

DB_DATABASE=Databasename

## All set

Now run the project in localhost or `php artisan serve` command
