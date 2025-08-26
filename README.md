# Social Network

An Object-Oriented Programming (OOP) project implementing a simple Social Networking system in C++.

## Project Structure

The project is organized into the following directories:

```
Social-Network/
├── headers/                    # Header files (.h, .hpp)
│   ├── Comment.h
│   ├── HelperFunctions.h
│   ├── MyString.h
│   ├── MyVector.hpp
│   ├── Question.h
│   ├── SerializeFunctions.h
│   ├── SocialNetwork.h
│   ├── System.h
│   ├── Topic.h
│   └── User.h
├── logic/                      # Implementation files (.cpp)
│   ├── Comment.cpp
│   ├── HelperFunctions.cpp
│   ├── MyString.cpp
│   ├── Question.cpp
│   ├── SerializeFunctions.cpp
│   ├── SocialNetwork.cpp
│   ├── System.cpp
│   ├── Topic.cpp
│   └── User.cpp
├── main.cpp                    # Main application entry point
├── SN.dat                      # Data persistence file
└── README.md                   # This file
```

## Compilation and Execution

To compile the project:

```bash
g++ -o main.exe main.cpp logic/*.cpp
```

To run the application:

```bash
./main.exe
```

## System Commands

The social networking system supports the following commands:

### User Management

- **`signup`** - Creates a new user account
  - Prompts for: first name, last name, password
- **`login`** - Log into an existing user account
  - Prompts for: username and password
- **`logout`** - Log out of the current user account
- **`whoami`** - Display information about the currently logged-in user

### Topic Management

- **`create`** - Create a new topic
  - Prompts for: topic title and description
- **`search <text>`** - Search for topics containing the specified text in their title
- **`open <title>`** - Open a topic by its title
- **`open <id>`** - Open a topic by its ID number
- **`about <id>`** - Display detailed information about a specific topic
- **`list`** - Show all questions in the currently open topic
- **`quit`** - Exit the current topic

### Post Management

- **`post`** - Create a new post in the currently open topic
  - Prompts for: post title and content
- **`p_open <title>`** - Open a post by its title
- **`p_open <id>`** - Open a post by its ID number
- **`p_close`** - Exit post reading mode

### Comment and Interaction System

- **`comment`** - Add a comment to the currently open post
  - Prompts for: comment content
- **`comments`** - Display all comments for the current post
- **`reply <id>`** - Reply to a specific comment
  - Prompts for: reply content
- **`upvote <id>`** - Add an upvote to a comment or post
- **`downvote <id>`** - Add a downvote to a comment or post

### System Commands

- **`help`** - Display the list of available commands
- **`exit`** - Exit the application (can be called from anywhere)

## Features

- **User Authentication**: Secure signup and login system
- **Topic-based Discussions**: Create and participate in topic-based conversations
- **Hierarchical Comments**: Post questions, comment on them, and reply to comments
- **Voting System**: Upvote and downvote posts and comments
- **Data Persistence**: All data is automatically saved to and loaded from `SN.dat`
- **Search Functionality**: Find topics by searching through titles
- **User Points System**: Track user engagement through voting

## Usage Example

1. Start the application: `./main.exe`
2. Create an account: `signup`
3. Log in: `login`
4. Create a topic: `create`
5. Open the topic: `open <topic_name>`
6. Post a question: `post`
7. Add comments and interact with other users

The system maintains all data between sessions, so your topics, posts, and comments will persist across application restarts.
