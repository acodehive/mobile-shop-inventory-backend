# Mobile Shop Inventory Management System (MSIMS)

## Project Overview

MSIMS is an Offline-First Inventory Management System designed specifically for mobile retail shops.

The application enables shop owners and staff to manage inventory efficiently while continuing to operate even without an internet connection.

## Objectives

- Inventory Management
- Mobile IMEI Tracking
- Accessory Stock Management
- Offline Data Storage
- Automatic Synchronization
- Push Notifications
- Professional Reporting

## Technology Stack

### Mobile

- Flutter
- Riverpod
- SQLite

### Backend

- Laravel 13
- PHP 8+
- MySQL

### Notifications

- Firebase Cloud Messaging (FCM)

## Users

### Owner

- Full Access

### Staff

- Limited Access

## Architecture

Flutter

↓

SQLite

↓

Sync Manager

↓

Laravel REST API

↓

MySQL

↓

Firebase Cloud Messaging

## Development Methodology

- Clean Architecture
- Repository Pattern
- SOLID Principles
- REST API
- Git Version Control