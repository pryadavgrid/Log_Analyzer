# Log Analyzer Tool (Python)

A simple **Log Analyzer Tool** built using Python.
This project reads a server log file, analyzes it, and shows useful statistics like **total requests, error counts, most frequent IP addresses, and most used endpoints**.

The tool is designed to be **memory efficient** and easy to understand for beginners learning **Python and Data Structures concepts**.

---

# Project Purpose

Servers generate log files that record every request made to the system.
These log files help developers and system administrators understand:

* Who is accessing the system
* Which pages or APIs are used the most
* How many errors occur
* System activity and traffic

This tool reads a log file and provides meaningful insights from it.

---

# Example Log Format

The tool works with log lines like this:

```
192.168.1.12 - - [01/Jan/2026:10:05:23] "GET /login HTTP/1.1" 200
```

Each line contains:

* IP Address
* Date and Time
* HTTP Method
* Endpoint
* HTTP Status Code

---

# Features

### 1. Log Statistics

The tool calculates:

* Total number of requests
* Successful requests (200)
* Client errors (400–499)
* Server errors (500–599)

Example output:

```
---------- Log Statistics ----------

Total Requests       → 1000
Total Success (200)  → 570
Total Client Error   → 220
Total Server Error   → 210
```

---

### 2. Top IP Addresses

The tool finds the **most frequent IP addresses** that accessed the server.

Example output:

```
---------- Top 5 IPs ----------

1. 192.168.1.12 → 32 requests
2. 192.168.1.35 → 29 requests
3. 192.168.1.8  → 28 requests
```

---

### 3. Top Endpoints

The tool also shows the **most used endpoints**.

Example output:

```
---------- Top 5 Endpoints ----------

1. /home → 120 requests
2. /dashboard → 115 requests
3. /login → 110 requests
```

---

# Project Structure

The project is implemented in **a single Python file**.

```
log_analyzer.py
sample_log_1000.txt
README.md
```

---

# How the Code Works

The program works in several steps.

### Step 1: Read Log File

The tool opens the log file and reads it **line by line**.

Why line by line?

Because reading the entire file into memory (`file.read()`) can be inefficient for very large log files.

Line-by-line reading makes the program **memory efficient**.

---

### Step 2: Parse Each Line

For every line in the log file, the program extracts:

* IP address (using Regular Expression)
* Endpoint
* HTTP status code

---

### Step 3: Count Data

The program uses Python dictionaries to store counts:

```
IP Address → Number of Requests
Endpoint → Number of Requests
```

Example:

```
{
  "192.168.1.12": 32,
  "192.168.1.35": 29
}
```

---

### Step 4: Compute Statistics

While processing the file, the program also calculates:

* Total requests
* Success responses
* Client errors
* Server errors

---

### Step 5: Display Results

The user can choose from a menu:

```
1. Show Log Statistics
2. Show Top IPs
3. Show Top Endpoints
4. Exit
```

The tool then prints the requested information.

---

# Memory Efficiency

Instead of loading the full log file into memory, the tool processes the file **line by line**.

Benefits:

* Works with large log files
* Low memory usage
* Faster processing

---

# Technologies Used

* Python 3
* Regular Expressions (`re` module)
* Dictionaries (Hash Map concept)
* File Handling

---

# Concepts Practiced in This Project

This project helps practice several programming concepts:

* File handling
* Regular expressions
* Dictionary-based counting
* Sorting data
* Basic log parsing
* Program structure design

It is a good beginner project for learning **Data Structures and Algorithms with Python**.

---

# How to Run the Project

### 1. Clone the repository

```
git clone <repository-url>
```

### 2. Move into the project folder

```
cd log-analyzer
```

### 3. Run the program

```
python3 final_log_analyzer.py
```

---

# Future Improvements

Possible improvements for this project:

* Use **Heap (Priority Queue)** for efficient Top-K queries
* Support very large log files
* Export results to **CSV or JSON**
* Add **command-line arguments**
* Add **real-time log monitoring**

---

# Learning Goal

This project is part of learning **Data Structures and Algorithms using Python**.

The goal is to understand:

* How to process large datasets
* How to analyze log files
* How to design efficient programs

