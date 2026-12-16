# Auction Platform

![CI](https://github.com/sujansap/AuctionPlatform/actions/workflows/ci.yml/badge.svg)

## About

This is a learning project. I built it to get hands-on with the .NET features that real-world backends use, step by step, instead of only reading about them.

It's a real-time auction platform: users list items, place bids, and everyone watching an auction sees the price update instantly. It's split into small services that talk to each other through events.

**What I'm practising:**
- Building and securing APIs with ASP.NET Core, EF Core and JWT authentication
- Event-driven architecture with RabbitMQ and MassTransit, including the transactional outbox
- Handling simultaneous bids safely with optimistic concurrency
- Real-time updates with SignalR
- Automated tests (unit tests and tests against a real Postgres in Docker) and CI with GitHub Actions

It's a work in progress. 


## How this was built

I built this project step by step as a way to learn, using Claude (Anthropic's AI assistant) as a tutor and pair-programmer. It helped me plan the architecture and explained concepts, and I used its suggestions as a starting point for the code.