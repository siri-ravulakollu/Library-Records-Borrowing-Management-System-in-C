# Library Management System in C

## 1. Project Overview

The Library Management System is a menu-driven application developed using C programming. It is designed to manage library book records efficiently.

The application allows users to add new books, display available books, count specific books, edit book information, take books from the library, search books by title or author, and save book records into a file.

The project uses Structures, Structure Pointers, Singly Linked Lists (SLL), Dynamic Memory Allocation, and File Handling. It maintains book records dynamically and retrieves previously saved information whenever the application is restarted.

## 2. Project File Structure

```text
Library_Management/
│
├── main.c
├── library.h
├── add_book.c
├── list_books.c
├── count_books.c
├── edit_book.c
├── take_book.c
├── find_book.c
├── file_handling.c
├── Makefile
├── README.txt
└── library.dat
```

## 3. File Description

| File Name | Description |
|---|---|
| main.c | Main function and menu-driven interface |
| library.h | Structure declaration and function prototypes |
| add_book.c | Adds new book records |
| list_books.c | Displays all available books |
| count_books.c | Counts available copies of a specific book |
| edit_book.c | Modifies existing book information |
| take_book.c | Issues books from the library |
| find_book.c | Searches books by title or author |
| file_handling.c | Saves and retrieves book records |
| Makefile | Compiles multiple C source files |
| README.txt | Project documentation and instructions |
| library.dat | Stores book records permanently |

## 4. Technologies and Concepts Used

- **Programming Language:** C
- **Data Structure:** Singly Linked List (SLL)
- **Structures:** Stores book details.
- **Pointers:** Maintains links between nodes.
- **Dynamic Memory Allocation:** Uses malloc() and free().
- **File Handling:** Uses fopen(), fprintf(), fgets(), and fclose().
- **Build Tool:** GCC Compiler and Makefile.

## 5. Features

1. Add new books to the library.
2. Display all available books.
3. Count copies of a specific book.
4. Edit book name, author, pages, and available copies.
5. Issue books from the library.
6. Search books by name or author.
7. Save book information in a file.
8. Retrieve previous records after restarting the application.
9. Prevent duplicate book-author combinations.

## 6. Compilation and Execution

Compile the project:

```bash
make
```

Execute the application:

```bash
./library
```

Clean generated object files and executable:

```bash
make clean
```

## 7. Expected Outcome

The application provides an efficient way to maintain library book records using linked lists and file handling. It demonstrates practical implementation of C programming concepts through a modular, menu-driven project.

## 8. Learning Outcomes

- Understanding Structures and Structure Pointers.
- Implementing Singly Linked Lists.
- Working with Dynamic Memory Allocation.
- Performing File Operations in C.
- Developing modular programs using multiple source files.
- Managing compilation using Makefiles.

## Developed by
Ravulakollu shirisha

Project :  Library Records & Borrowing Management System in C

