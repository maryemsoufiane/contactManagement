# Contact Management API

## 🎯 Why this project?

I created this project for a simple reason: **to code by myself again.**

With the growing use of AI tools, it is easy to get used to asking for solutions instead of thinking, searching, making mistakes, debugging, and building things step by step.

So I decided to take a step back from AI and rebuild this project **by myself**, even if the starting point is just a simple Contact Management API.

This repository is my way to:

* 🧠 Review concepts that I may have forgotten or become less comfortable with because of AI.
* 💻 Practice coding without relying on AI to write the solution for me.
* 🔎 Understand what happens behind the code instead of just copying a solution.
* 🐛 Make mistakes, debug them, and learn from them.
* 🚀 Progress step by step from a simple CRUD API to a more advanced application.
* ❤️ Rediscover the feeling and satisfaction of writing code myself.

## 📚 Learning Journey

I am intentionally starting with a simple project and will develop it progressively.

The goal is not to build something impressive from the beginning.

The goal is to **understand every step**.

### Level 1 — Fundamentals

* C# fundamentals
* Classes and objects
* Interfaces
* Collections
* LINQ
* Exception handling
* Async / Await
* HTTP fundamentals
* REST APIs
* ASP.NET Core
* Controllers
* Routing
* Model Binding
* Model Validation
* HTTP status codes
* Swagger / OpenAPI
* Postman

### Level 2 — Data & Architecture

* Entity Framework Core
* PostgreSQL
* DbContext
* Migrations
* LINQ
* Relationships
* DTOs
* Dependency Injection
* Service Layer
* Repository Pattern
* Clean Architecture

### Level 3 — Real Application Features

* Authentication
* Authorization
* JWT
* Role-based access
* Global exception handling
* Logging
* Validation
* Pagination
* Filtering
* Searching
* Sorting
* API versioning

### Level 4 — Advanced

* Unit testing
* Integration testing
* Docker
* CI/CD
* Redis
* Caching
* Background services
* WebSockets / SignalR
* Microservices
* Azure
* Monitoring
* Performance optimization
* Security

## 🛠️ Current Stack

* C#
* ASP.NET Core
* REST API
* Swagger
* Postman

More technologies will be added progressively as the project evolves.

## ▶️ Getting Started

Prerequisite: the [.NET 10 SDK](https://dotnet.microsoft.com/download).

```bash
git clone https://github.com/maryemsoufiane/contactManagement.git
cd contactManagement/ContactManagement.Api
dotnet run
```

The API listens on `http://localhost:5094`. In development, Swagger UI is available at `http://localhost:5094/swagger`.

## 🔗 API Endpoints

Base path: `/api/Contacts`

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/Contacts` | List contacts |
| `GET` | `/api/Contacts/{id}` | Get a contact by id |
| `POST` | `/api/Contacts` | Create a contact |
| `PUT` | `/api/Contacts/{id}` | Update a contact |
| `DELETE` | `/api/Contacts/{id}` | Delete a contact |

A contact has an `id`, `firstName`, `lastName`, `email`, `phoneNumber` and a `createdAt` timestamp.

There is no database yet: contacts are kept in an in-memory list inside the controller. Persistence with Entity Framework Core and PostgreSQL is part of Level 2 above.

## 🚧 Project Status

This project is intentionally being developed **step by step**.

I don't want to rush to the final architecture.

Each new feature should be an opportunity to understand a concept, write the code myself, make mistakes, debug them, and improve the implementation.

**Simple first. Advanced later.**

## 🤖 My Rule About AI

For this project, AI is not going to write the code for me.

I can use documentation, search, debugging tools, and official resources when I am stuck, but I want to make the important decisions and write the implementation myself.

The objective is not to prove that I can code without ever using AI.

The objective is to make sure that **I still know how to code without depending on it.**

## ❤️ The Real Goal

This repository is more than a technical project.

It is a small reminder that coding is not only about producing a working application.

It is also about:

> thinking, experimenting, getting stuck, debugging, understanding, and finally seeing your own code work.

Even if this starts with a simple Contact Management API, I want to take it as far as I can.

**One concept at a time.
One bug at a time.
One feature at a time.**

Let's code. 🚀
