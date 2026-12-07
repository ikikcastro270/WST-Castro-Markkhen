# Web Application Analysis

**Chosen Web Application:** Google Classroom

## 1. Name and Purpose
Google Classroom kay maka add ug activity ug maka submit ug task, activity and assignment.

## 2. Intended Users
teacher, student

## 3. Frontend Features
Login page nga naay "Sign in with Google" button
Dashboard nga naay class cards
Class page nga naay tabs: Stream, Classwork, ug People
Stream para sa announcements ug comments
Classwork para sa assignments ug materials
"Create" o "+" button para sa pag-add ug assignment o announcement
"Turn in" o "Add or create" button sa assignment page
File attachment o upload button
Notifications ug to-do list icon
Responsive layout, nga mo-adjust sa screen sa desktop o mobile

## 4. Possible Backend Processes
Pag-verify sa login gamit ang Google account
Pag-check kung kinsa ang teacher ug kinsa ang student, ug kinsa ang may permiso sa klase
Pag-save sa mga file nga gi-upload o gi-attach
Pag-record sa oras sa submission (aron makita kung late ba)

## 5. Possible Database Information
Users (teachers ug students, ug ang ilang email)
Classes ug kinsa ang members
Announcements ug comments sa Stream
Assignments (title, description, due date)

## 6. Client-Server Communication
Unsa ang gipadala sa browser: HTTP request (GET aron mag-load sa page, POST o PUT aron mag-submit)
Unsa ang gipadala sa server: data sama sa text sa announcement, file, o login token
Unsa ang balik: kasagaran JSON data o HTML page
Paagi sa pag-update: ang JavaScript mo-update sa bahin sa page nga kinahanglan usbon, dili ang tibuok page
Seguridad: HTTPS, ug cookies o tokens para sa login