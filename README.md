# Budgetly

## Description
Cloud-based inventory and budgeting app for a cement block family business.

## Features
- Product management
- Raw material management
- Inventory
- Quoting
- Order & installation
- Reporting
- User roles

## Installation
Follow the standard Laravel installation steps:
1. Clone the repository.
2. Run `composer install` to install the dependencies.
3. Set up your `.env` file and run `php artisan migrate` to create the database tables.
4. Run `php artisan serve` to start the application.

## Example API Usage
### Get Products
```bash
GET /api/products
```

### Post Product
```bash
POST /api/products
{
    "name": "Product Name",
    "price": 100,
    "quantity": 50
}
```

## How to Contribute
1. Fork the repository.
2. Create a new branch (`git checkout -b feature-branch`).
3. Make your changes and commit them (`git commit -m 'Add some feature'`).
4. Push to the branch (`git push origin feature-branch`).
5. Open a pull request.

## License
This project is licensed under the MIT License.

## Contact
For any inquiries, please contact tzmehhussain007.