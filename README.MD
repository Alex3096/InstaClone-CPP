# InstaClone — C++ Social Media Application

A console-based social media backend modeled after Instagram, built in C++ to demonstrate Object-Oriented Programming (OOP) architecture, dynamic memory management, and custom linked data structures.

## Key Features
* **User Profile Management:** Create, search, and manage user accounts, usernames, and bios (`User.h` / `User.cpp`).
* **Post & Media Handling:** Create, edit, and display user posts with support for different media types (`Post.h` / `Post.cpp`).
* **Custom Data Structures:** Built a templated linked-list bag container (`LinkedBag`, `Node`, `BagInterface`) from scratch for dynamic collection storage and traversal.
* **Interactive CLI:** Menu-driven terminal interface (`InstagramMain.cpp` / `Instagram340.cpp`) for navigating user feeds, viewing profiles, and managing content.

## Tech Stack & Concepts
* **Language:** C++ (C++11 or later)
* **Core Concepts:** Encapsulation, Inheritance, Polymorphism, Abstract Data Types (ADTs), Templates, Pointers & Dynamic Memory Allocation

## Project Structure
```text
├── InstagramMain.cpp    # Application entry point and interactive CLI menu loop
├── Instagram340.h/.cpp  # Core platform controller managing users and feeds
├── User.h/.cpp          # User profile class and post collection management
├── Post.h/.cpp          # Post and media representation using OOP
├── BagInterface.h       # Abstract interface defining Bag ADT operations
├── LinkedBag.h/.cpp     # Linked-list implementation of BagInterface
└── Node.h/.cpp          # Generic node class for dynamic linked storage
```

## How to Compile & Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd instaClone-CPP
   ```

2. **Compile the source files using `g++`:**
   ```bash
   g++ -std=c++11 *.cpp -o instaclone
   ```

3. **Run the executable:**
   ```bash
   ./instaclone
   ```

## Example Usage
1. Launch the executable in your terminal.
2. Select an option from the main menu to register a new user or log into an existing profile.
3. Create posts, attach media details, and view your updated profile feed.
