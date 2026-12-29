# CSA04 – Operating Systems | Assignment 1

**Student:** Yuvan Shankar G  
**Register Number:** 1972260085  
**Course Outcome:** CO1

## Contents
- `Documentation/` – completed Word assignment
- `Task-05-System-Calls/` – C program demonstrating file system calls
- `Task-06-Process-Control/` – C program demonstrating fork, exec and wait
- `Task-09-Memory-Hierarchy/` – average memory access-time calculation

## Requirements
Linux, GCC and (for Task 5 tracing) strace.

On Ubuntu:
```bash
sudo apt update
sudo apt install build-essential strace
```

## Compile and run

Task 5:
```bash
cd Task-05-System-Calls
gcc -std=c11 -Wall -Wextra -O2 task5.c -o task5
./task5
strace -c ./task5
```

Task 6:
```bash
cd Task-06-Process-Control
gcc -std=c11 -Wall -Wextra -O2 task6.c -o task6
./task6
```

Task 9:
```bash
cd Task-09-Memory-Hierarchy
gcc -std=c11 -Wall -Wextra -O2 task9.c -o task9
./task9
```

## GitHub upload
Create a repository named `CSA04-1972260085-Assignment1`, then run:
```bash
git init
git add .
git commit -m "Complete CSA04 Operating Systems Assignment 1"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/CSA04-1972260085-Assignment1.git
git push -u origin main
```
Replace `YOUR-USERNAME` with your GitHub username.

## Submission reminder
Run the programs yourself and add actual terminal screenshots, strace output and benchmark measurements if required. Do not present illustrative benchmark values as measured results.
