# StayHub – Optimized MERN Accommodation Platform

A full-stack accommodation listing and booking application built using MongoDB, Express.js, React.js and Node.js (MERN).

StayHub incorporates network-aware API communication and frontend optimization techniques designed to improve data transfer efficiency, request handling and resource loading.

## Features

- User registration and authentication
- Accommodation listing and management
- Property search and browsing
- Listing details and reviews
- Server-side search
- Pagination
- Debounced search requests
- Brotli response compression
- HTTP caching and ETag handling
- Lazy image loading
- MongoDB database integration
- Optional Cloudinary image management

## Technology Stack

**Frontend**
- React 18
- React Router
- Vite
- JavaScript

**Backend**
- Node.js
- Express.js
- REST APIs

**Database**
- MongoDB
- Mongoose

**Authentication**
- JSON Web Tokens
- bcryptjs

**Image Management**
- Cloudinary (optional)

## Performance Optimization

This version incorporates six optimization techniques:

1. Pagination to limit records returned per request.
2. Server-side search to process queries on the backend.
3. Debounced search to reduce unnecessary API requests.
4. Brotli compression to reduce response payload size.
5. Cache and ETag handling to support conditional HTTP requests.
6. Lazy image loading to defer unnecessary image downloads.

## Research Context

StayHub was developed as the practical application for the research study:

**Design and Performance Evaluation of Network-Aware API Communication Strategies in Full-Stack Web Development.**

The research evaluates the effects of selected optimization strategies under simulated network latency conditions.

The measured results demonstrate that different optimizations affect different performance characteristics. For example, the recorded compression experiment achieved a 96.25% reduction in encoded response size, while the main benchmark did not show consistently lower median response times for the optimized configuration.

## Local Installation

### Requirements
- Node.js
- npm
- MongoDB

### Installation

```bash
npm ci
```

Create a `.env` file using `.env.example` and configure your environment variables.

### Environment Variables

```env
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=your_secure_random_secret
```

Cloudinary variables are optional if image upload functionality is enabled.

### Run the Application

Start the backend:

```bash
npm run dev:server
```

Start the frontend in a separate terminal:

```bash
npm run dev
```

Build the frontend:

```bash
npm run build
```

Run the production server:

```bash
npm start
```

Refer to the project scripts and configuration for the exact available commands.

## Deployment

The application can be deployed as a single Node.js Web Service on Render, with MongoDB Atlas providing the cloud database.

## Security

- Do not commit `.env` files.
- Do not expose MongoDB credentials.
- Do not publish JWT secrets or Cloudinary API secrets.
- Review dependencies and security advisories before production deployment.

## Academic Project

This repository contains the optimized application implementation. The unpublished academic research manuscript is maintained separately.

## License

No open-source license has been assigned yet. All rights remain reserved by the copyright holder unless a license is added.
