# Getting Started with Go (Golang) – A Beginner’s Guide

## 1️⃣ Title & Objective

### Technology Chosen
Go (Golang)

### Why I Chose It
- Simple and readable language  
- Compiled and fast  
- Widely used for backend systems and APIs  
- Built-in concurrency with goroutines

### End Goal
- Install Go  
- Create a Go module  
- Build and run a minimal working console application  
- Document the process clearly  

---

## 2️⃣ Quick Summary of the Technology

### What is Go?
Go is an open-source, compiled programming language developed by [Google](https://golang.org/) in 2009.  
It is designed to be simple, fast, efficient, and scalable.

### Where is it Used?
- Backend APIs  
- Cloud services  
- DevOps tools  
- Microservices  
- CLI tools

### Real-World Example
- Tools like [Docker](https://www.docker.com/) and [Kubernetes](https://kubernetes.io/) are written in Go.

---

## 3️⃣ System Requirements

### Operating System
- Windows / Linux / macOS

### Required Tools
- Go installed (latest stable version)  
- Visual Studio Code (recommended editor)

### Required Packages
- None (Go has its own package manager)

---

## 4️⃣ Installation & Setup Instructions

### Step 1: Install Go
Download and install Go from the official website: [https://golang.org/dl/](https://golang.org/dl/)

### Step 2: Verify Installation
Open terminal and run:

go version

## Expected Outcome

go version go1.22 windows/amd64
### Step 3: Create Project Folder
mkdir hello-go
cd hello-go

### Step 4: Initialize a Go Module
go mod init hello-go

This creates a go.mod file.

### Step 5: Minimal Working Example
What the Example Does

Prints "Hello, World"

Confirms Go is installed and working

Demonstrates module initialization and execution

Code (main.go)
package main

import "fmt"

func main() {
    fmt.Println("Hello, World from Go!")
}

## Run the Program

go run main.go
## Expected Output

Hello, World from Go!

### Step 6: AI Prompt Journal
## Prompt 1

Prompt Used:

“Explain Go programming to a beginner.”

AI Helpfulness:

Clarified compilation vs interpretation

Explained static typing

Introduced goroutines

Evaluation: ⭐⭐⭐⭐☆

## Prompt 2

Prompt Used:

“Give me a step-by-step guide to install Go and create a simple Hello World program.”

AI Helpfulness:

Provided CLI commands

Explained go mod init

Clarified project structure

Evaluation: ⭐⭐⭐⭐⭐

## Prompt 3

Prompt Used:

“What are common beginner mistakes in Go setup?”

AI Helpfulness:

Identified PATH issues

Explained module initialization requirement

Evaluation: ⭐⭐⭐⭐☆

## Reflection

AI significantly helped with:

Structuring the learning path

Generating correct commands

Explaining Go module system

However, manual verification and testing were necessary.

### Step 7: Common Issues & Fixes
Issue 1: go is not recognized

Cause: Go not added to PATH
Fix: Reinstall Go and restart terminal

Issue 2: Running file outside module

Error: Module not initialized
Fix: Run go mod init project-name

Issue 3: VS Code not detecting Go

Fix: Install Go extension in VS Code and restart editor

### Step 8: References

Go Official Documentation

Go by Example

GeeksforGeeks Go Tutorial

W3Schools Go Tutorial

### Step 9: Working Codebase Structure
hello-go/
│
├── main.go
├── go.mod
├── README.md
└── TOOLKIT.md

### Step 10: README.md 

# Hello Go Project

## Requirements
- Go installed

## Run Instructions
1. Clone repository  
2. Navigate into folder  
3. Run:

   go run main.go
