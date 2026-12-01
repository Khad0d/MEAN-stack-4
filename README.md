# MEAN-stack-4
In this project, I built a simple Book Register web app on AWS using MEAN (MongoDB, Express, AngularJS, Node.js).

## Step 0 – Create the Server

I created an Ubuntu 24.04 server on AWS, logged in with SSH and added 2 GB of swap memory.

## Step 1 – Install Node.js

```bash
sudo apt update
sudo apt upgrade
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
```

## Step 2 – Install MongoDB

MongoDB is the database. It stores the book records. This time it runs on my own server.

```bash
sudo apt-get install -y mongodb-org
sudo systemctl start mongod
sudo systemctl enable mongod
sudo systemctl status mongod
```

![MongoDB running](<Screenshot 2026-12-01 162046.png>)

## Step 3 – Create the Project

I created a Books folder and installed Express, Mongoose and body-parser.

```bash
mkdir Books && cd Books
npm init
npm install body-parser express mongoose
```

![package.json](<Screenshot 2026-12-01 162606.png>)

I created server.js, the routes, the book model and the web page.

![Folder structure](<Screenshot 2026-12-01 162658.png>)

## Step 4 – Run the App

```bash
node server.js
```

![Server running](<Screenshot 2026-12-01 162739.png>)

I tested it from inside the server with curl. It returned the HTML page.

```bash
curl -s http://localhost:3300
```

![curl test](<Screenshot 2026-12-01 162804.png>)

I opened port 3300 on AWS and opened the app in my browser. I added books, and they were saved in MongoDB.

![Book Register](<Screenshot 2026-12-01 161803.png>)

## Changes from the Guide

- I used Ubuntu 24.04 and t3.micro instead of Ubuntu 20.04 and t2.nano.
- I used Node.js 22 because Node.js 12 is no longer supported.
- I installed MongoDB 8.0 from MongoDB's official repository, because the old `mongodb` package no longer exists. The service is called `mongod`.
- I updated routes.js to use async/await and findOneAndDelete, because the new Mongoose no longer supports callbacks or findOneAndRemove.
- I used `127.0.0.1` instead of `localhost` in the database address so Node.js connects correctly.

## What I Learned

- What the MEAN stack is and how it differs from MERN
- How to install and run MongoDB on my own server
- How Express routes handle GET, POST and DELETE requests
- How AngularJS connects a web page to the backend
- How to update old code to work with new versions
