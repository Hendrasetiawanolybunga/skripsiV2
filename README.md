# Skripsi - Real-Time Notification System

## Overview
This project implements a full real-time notification system using Django Channels, Celery, and Redis for an e-commerce application.

## Features
- Real-time in-app notifications using WebSockets
- Asynchronous task processing with Celery
- Daily birthday and loyalty checks
- Automatic discount creation for eligible customers
- Toast notifications and badge updates in real-time

## Technology Stack
- Django 4.2
- Django Channels 4.0
- Celery 5.3
- Redis 5.0
- Daphne 4.0

## Implementation Details

### Files Created/Modified

1. **Project Configuration**
   - `ProyekBarokah/settings.py` - Added Channels, Celery configuration
   - `ProyekBarokah/asgi.py` - ASGI application for WebSocket support
   - `ProyekBarokah/celery.py` - Celery configuration
   - `ProyekBarokah/__init__.py` - Celery app initialization

2. **Task Management**
   - `admin_dashboard/tasks.py` - Celery tasks for notifications and birthday checks
   - `admin_dashboard/management/commands/check_birthday.py` - Updated to use Celery task

3. **WebSocket Implementation**
   - `admin_dashboard/routing.py` - WebSocket URL routing
   - `admin_dashboard/consumers.py` - WebSocket consumer for real-time notifications

4. **Frontend Integration**
   - `templates/base.html` - JavaScript for WebSocket connection and real-time updates

5. **Admin Integration**
   - `admin_dashboard/admin.py` - Updated to use Celery tasks for notifications
   - `admin_dashboard/views.py` - Updated to use Celery tasks for notifications

## Setup Instructions

1. Install Redis server and start it
2. Install dependencies: `pip install -r requirements.txt`
3. Run Django migrations: `python manage.py migrate`
4. Start Celery worker: `celery -A ProyekBarokah worker --loglevel=info`
5. Start Celery beat scheduler: `celery -A ProyekBarokah beat --loglevel=info`
6. Start Django server with Daphne: `daphne ProyekBarokah.asgi:application`

## How It Works

1. **Notification Creation**: When events occur (order status changes, product updates, etc.), Celery tasks are triggered to create notifications in the database and send them via WebSocket.

2. **Real-time Updates**: Connected clients receive notifications instantly through WebSocket connections and update the UI without page refresh.

3. **Daily Checks**: Celery Beat runs a daily task to check for customer birthdays and loyalty status, automatically creating discounts and sending notifications.

4. **Frontend Experience**: Users see toast notifications and badge updates in real-time when new notifications arrive.

## Key Components

### Celery Tasks
- `send_notification_task` - Creates database notifications and sends via WebSocket
- `check_birthday_and_loyalty_task` - Daily check for birthday/loyalty customers

### WebSocket Consumer
- `NotificationConsumer` - Handles WebSocket connections and message distribution

### Frontend JavaScript
- Manages WebSocket connection
- Updates notification badges
- Displays toast notifications