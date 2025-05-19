# Reddit Clone

A Reddit-like web application built with Ruby on Rails 8.0. This project is intended as a learning exercise to explore Rails, modern asset pipelines, and common web development practices.

Inspired from the following Youtube tutorial [by Malachi Rails](https://www.youtube.com/watch?v=Fb_EaLkuYbk).

## Features

- User authentication and registration
- Create, edit, and delete posts
- Comment and voting on posts
- Join subreddits
- Search functionality
- Friendly URLs using slugs ([`friendly_id`](Gemfile))
- Responsive design with [SimpleCSS](https://simplecss.org/)
- PostgreSQL database

## Getting Started

### Prerequisites

- Ruby (see `.ruby-version` for version)
- PostgreSQL
- Node.js (for JavaScript dependencies, if needed)
- Bundler

### Setup

1. **Clone the repository:**
   ```sh
   git clone https://github.com/yourusername/reddit-clone.git
   cd reddit-clone