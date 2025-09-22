# HOW TO RUN Budgetly (Laravel) App

## Cloning the Repository
To get started, clone the repository to your local machine using the following command:
```bash
git clone https://github.com/tzmehhussain007/tzmehhussain007.git
```

## Installing Dependencies
Navigate to the project directory and install the required PHP dependencies using Composer:
```bash
cd tzmehhussain007
composer install
```

## Environment Setup
Copy the `.env.example` file to create your `.env` file:
```bash
cp .env.example .env
```
Then, configure your environment variables in the `.env` file (e.g., database connection, application URL).

## Generating App Key
Generate the application key by running the following command:
```bash
php artisan key:generate
```

## Running Migrations
Run the database migrations to set up your database schema:
```bash
php artisan migrate
```

## Starting the Server
You can start the Laravel development server using:
```bash
php artisan serve
```
The application will be available at `http://localhost:8000`.

## Troubleshooting
- Ensure that your PHP version meets the Laravel requirements.
- Make sure you have the necessary PHP extensions installed.
- Check your database configuration in the `.env` file.

## Optional NPM Steps
If your project includes frontend assets, you may need to install Node.js dependencies and compile them:
```bash
npm install
npm run dev
```