# 🔎 Inverted Search using Data Structures

A C-based **Inverted Search** application that creates an index of words across multiple text files and allows fast searching using a **hash table and linked lists**.

## 📌 Project Brief

Implemented an inverted index that maps each word to the files in which it appears, along with its occurrence count. The project provides options to **create, display, search, update, and save** the database.

## 🛠️ Technologies Used

* **C Programming**
* **Hash Tables**
* **Linked Lists**
* **Dynamic Memory Allocation**
* **File Handling**
* **String Handling**
* **Command-Line Arguments**

## ✨ Features

* Create an inverted database from multiple text files
* Display the complete database
* Search for a word and find the files containing it
* Display the occurrence count of words in each file
* Add new files and update the existing database
* Save the database to a file
* Validate input files
* Detect empty, invalid, and duplicate files

## 🧠 Data Structures Used

### Hash Table

A hash table of **26 buckets** is used.

```text
0 → a
1 → b
2 → c
...
25 → z
```

The first character of each word determines its bucket.

### Main Linked List

Stores unique words:

```text
Word → File Count → Sub List
```

### Sub Linked List

Stores information about each file containing the word:

```text
File Name → Word Count
```

This structure allows the program to efficiently maintain the relationship between **words, files, and occurrence counts**.

## ⚙️ How It Works

### 1. Create Database

The program reads all valid input text files, extracts words, removes unwanted characters, converts them to lowercase, and inserts them into the hash table.

Duplicate words in the same file increase their occurrence count.

### 2. Display Database

Displays each indexed word along with:

* Number of files containing the word
* File names
* Number of occurrences in each file

Example:

```text
Word: hello    File Count: 2
    File Name: file1.txt    Word Count: 3
    File Name: file2.txt    Word Count: 1
```

### 3. Search Word

The user enters a word, and the program searches the corresponding hash bucket.

Example:

```text
Enter word to search: hello

Word "hello" is present in 2 file(s)
File : file1.txt — 3 time(s)
File : file2.txt — 1 time(s)
```

### 4. Update Database

Allows a new text file to be added to the existing database without recreating the complete index.

### 5. Save Database

Stores the generated inverted index in a database file for later reference.

## 🚀 Compilation

Compile all C files using GCC:

```bash
gcc *.c -o inverted_search
```

## ▶️ Run

Provide the text files as command-line arguments:

```bash
./inverted_search file1.txt file2.txt file3.txt
```

Example:

```bash
./inverted_search file1.txt file2.txt file3.txt
```

The program first validates the files and then displays the menu:

```text
--------------------------------
1. Create Database
2. Display Database
3. Search Word
4. Save Database
5. Update Database
6. Exit
--------------------------------
Enter Your Choice:
```

## 📂 Project Structure

```text
Inverted-Search/
│
├── Main.c
├── create_db.c
├── Display.c
├── Search.c
├── update.c
├── save.c
├── validation.c
├── Header.h
│
├── file1.txt
├── file2.txt
├── file3.txt
├── file4.txt
│
├── backup.txt
└── README.md
```

## 📚 Key Challenges & Learnings

* **Designing the inverted index structure** improved my understanding of data indexing, organization, and efficient data retrieval.
* **Handling hash collisions, duplicate words, and word occurrence counts** strengthened my understanding of hashing and linked list implementation.
* **Managing dynamic memory and file validation** improved my skills in pointers, memory management, file handling, and debugging.
* **Implementing database creation, searching, updating, and saving** provided practical experience in building a complete data-driven C application.

## 🌐 Real-World Applications

Inverted indexing is commonly used in:

* Search engines
* Document search systems
* File search utilities
* Text editors
* Information retrieval systems

## 👨‍💻 Author

**Vrushabh Mule**

**Project:** Inverted Search using Data Structures
