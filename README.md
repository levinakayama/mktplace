Marketplace Search Engine API

Backend system that simulates a marketplace search platform similar to property search in booking applications.

The goal of this project is to demonstrate the design of a scalable backend architecture capable of indexing, filtering, and ranking large sets of property data.

The system exposes REST APIs for property ingestion and search operations, using a search engine optimized for full-text queries and filtering.

Architecture Overview

This project follows a modular backend architecture focused on scalability, maintainability, and separation of concerns.

Main components:

API Layer → REST endpoints for property management and search

Service Layer → business logic and search orchestration

Data Layer → persistent storage and indexing

Search Engine → optimized full-text search and filtering

Architecture style:

Layered architecture

Clean architecture principles

Containerized services

Tech Stack

Backend

Node.js

TypeScript

Express / Fastify

Database

PostgreSQL

Search Engine

OpenSearch

Infrastructure

Docker

Docker Compose

Optional

Redis (caching layer)

Features
Property Indexing

Allows ingestion of property listings into the system and indexing them for search queries.

Example property object:

{
  "id": "apt_1023",
  "title": "Modern apartment near the beach",
  "description": "Beautiful apartment with ocean view",
  "price_per_night": 120,
  "location": "Rio de Janeiro",
  "bedrooms": 2,
  "rating": 4.8,
  "amenities": ["wifi", "pool", "air conditioning"]
}

Property Search

Search endpoint supports full-text queries combined with structured filters.

Example:

GET /search?q=beach&location=rio&max_price=200

Supported filters:

location

price range

number of bedrooms

rating

amenities

Search Ranking

Results can be ranked by:

relevance

price

rating

The search engine uses scoring mechanisms to prioritize the most relevant properties.

Autocomplete

Autocomplete endpoint suggests properties or locations based on partial queries.

Example:

GET /autocomplete?q=bea

Project Structure
marketplace-search-engine
│
├── src
│   ├── controllers
│   ├── services
│   ├── repositories
│   ├── search
│   ├── routes
│   └── server.ts
│
├── docker
│
├── docker-compose.yml
│
├── README.md
│
└── package.json
Running the Project

Prerequisites

Node.js

Docker

Docker Compose

Start services:

docker-compose up

Run API:

npm install
npm run dev

The API will be available at:

http://localhost:3000

Example Endpoints

Create property

POST /properties

Search properties

GET /search

Autocomplete

GET /autocomplete

Engineering Goals

This project focuses on demonstrating:

scalable backend architecture

full-text search implementation

search indexing strategies

filtering and ranking systems

containerized infrastructure

clean code organization

Future Improvements

Possible improvements include:

caching layer with Redis

geolocation search

search analytics

machine learning ranking signals

distributed search clusters

Author

Levi Nakayama
Senior Backend Engineer
