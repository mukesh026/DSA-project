# Bus Ticket Reservation System

## Introduction
This project implements a **Bus Ticket Reservation System** in Python. It efficiently manages bus schedules and reservations using advanced data structures. The system allows users to view scheduled trips, book tickets, and cancel reservations. It effectively handles data for vehicles, trips, and passenger details, ensuring a smooth booking experience.

## Features

-   **Trip Management**: 
    -   Add new bus trips with details like vehicle number, seating capacity, pick-up/drop-off locations, and departure time.
    -   Organizes trips efficiently for quick access.

-   **Search & View Trips**: 
    -   Retrieve a list of available buses for a specific route (pick-up location) within a given time range.
    -   Filter trips by destination.

-   **Ticket Booking**: 
    -   Book tickets for a specific trip.
    -   Captures passenger details (Name, Age, Gender).
    -   Automatically updates booked seats and efficiently manages capacity.

-   **Cancellation System**: 
    -   Cancel booked tickets.
    -   Updates seat availability immediately upon cancellation.

-   **Data Persistence**: 
    -   Maintains persistent logs for trips (`trip_log.txt`) and booked tickets (`ticket_log.txt`).
    -   Automatically loads data on startup, ensuring no data loss between sessions.

## Technical Implementation

The system is built using **Object-Oriented Programming (OOP)** principles in Python.

### Key Components:
-   **Vehicle**: Manage vehicle attributes and their associated trips.
-   **Trip**: specific journey details including route and passenger info.
-   **Location**: Handles services available from a specific origin.
-   **transportService**: Manages routes to specific destinations using AVL Trees.
-   **AVLTree**: Used to store and sort trips based on **departure time**. This ensures that trip data is kept balanced and allows for potential `O(log n)` retrieval times.

### Key Data Structures:
-   **AVL Tree**: A self-balancing Binary Search Tree (BST) used to maintain trips sorted by time complexity of operations remains logarithmic with respect to the number of trips.

## Getting Started

### Prerequisites
-   Python 3.x installed on your system.

### How to Run
1.  Ensure `avl_f.py` is in your working directory.
2.  Run the script using Python:
    ```bash
    python avl_f.py
    ```
3.  Follow the on-screen interactive menu to:
    -   Add trips
    -   Show available trips
    -   Book or Cancel tickets
    -   View booking details

## Usage Example
1.  **Add a Trip**: Enter Option `1` and provide vehicle and route details.
2.  **View Trips**: Enter Option `2` to see what buses are running from a location within a time window.
3.  **Book Ticket**: Enter Option `3`, specify the trip and passenger details.
4.  **Check Ticket**: Enter Option `5` to view details for a passenger.

## Contributors
-   Chahat Baranwal
-   Bibek Bikash Sonowal
-   Mukesh Kumar
-   Shikhar Sonkar