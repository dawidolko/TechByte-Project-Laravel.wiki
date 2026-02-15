# TechByte Project Laravel

[![Build](https://img.shields.io/github/actions/workflow/status/dawidolko/TechByte-Project-Laravel/Build.yml?label=build&logo=github)](https://github.com/dawidolko/TechByte-Project-Laravel/actions)
[![License](https://img.shields.io/github/license/dawidolko/TechByte-Project-Laravel)](https://github.com/dawidolko/TechByte-Project-Laravel/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/dawidolko/TechByte-Project-Laravel?style=social)](https://github.com/dawidolko/TechByte-Project-Laravel/stargazers)

## Overview

A technology news and blog platform built with Laravel framework, featuring article management, user commenting, categories, and content publishing system. This full-stack application provides a complete blogging solution for tech enthusiasts with rich text editing, SEO optimization, and social sharing capabilities.

### Key Features

- 📰 **Article Management** - Create and publish tech articles
- 💬 **Comment System** - User engagement and discussions
- 🏷️ **Categories & Tags** - Organized content classification
- 👤 **User Profiles** - Author pages and contributions
- 🔍 **Search Functionality** - Find articles quickly
- 📊 **Analytics Dashboard** - Track views and engagement
- 📱 **Responsive Design** - Mobile-optimized reading
- 🔐 **Admin Panel** - Content moderation and management

## Technology Stack

- **Laravel** - PHP framework
- **MySQL** - Database management
- **Blade** - Templating engine
- **JavaScript** - Frontend interactivity
- **CSS3** - Styling and layout
- **Bootstrap** - UI components
- **Rich Text Editor** - Content creation

## Project Structure

```
TechByte-Project-Laravel/
├── app/
│   ├── Http/
│   ├── Models/
│   └── Services/
├── resources/
│   ├── views/
│   ├── js/
│   └── css/
├── database/
├── routes/
└── README.md
```

## Quick Start

```bash
# Clone repository
git clone https://github.com/dawidolko/TechByte-Project-Laravel.git

# Navigate to project
cd TechByte-Project-Laravel

# Install dependencies
composer install

# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate

# Run migrations
php artisan migrate

# Seed database
php artisan db:seed

# Start development server
php artisan serve
```

## Author

**Dawid Olko**
- GitHub: https://github.com/dawidolko

## License

This project is licensed under the MIT License - see the LICENSE file for details.