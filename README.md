# Products API

A simple RESTful API built with ASP.NET Core Web API for managing products.

## Features
- Get all products / get product by id
- Add, update, and delete products
- Proper HTTP status codes (200, 201, 204, 404)
- Swagger UI for testing

## Tech Stack
- C#
- ASP.NET Core Web API
- Swagger / OpenAPI

## Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/products | Get all products |
| GET | /api/products/{id} | Get a product by id |
| POST | /api/products | Create a product |
| PUT | /api/products/{id} | Update a product |
| DELETE | /api/products/{id} | Delete a product |

## Run Locally
1. Clone the repository
2. Open the solution in Visual Studio 2022
3. Press F5 to run
4. Open Swagger at `https://localhost:<port>/swagger`

## Example Request
POST /api/products
{ "name": "Tablet", "price": 5000 }

## Next Steps
- Add SQL Server with Entity Framework Core
- Add DTOs and validation
- Add JWT authentication
