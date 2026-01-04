# DevOps Intern Assignment – Flask & MongoDB on Kubernetes

## Overview
This project demonstrates the deployment of a Python Flask application connected to a MongoDB database on a Kubernetes cluster using Minikube.  
The setup follows Kubernetes best practices including containerization, service discovery, persistent storage, autoscaling, and resource management.

---

## Application Details

### Flask Application
**Endpoints:**
- `/` – Returns a welcome message with the current timestamp
- `/data`
  - `POST` – Inserts JSON data into MongoDB
  - `GET` – Retrieves all stored data

### Database
- MongoDB is used as the backend database
- Authentication is enabled using username and password
- Data persistence is ensured using Kubernetes Persistent Volumes

---

## Dockerization

### Dockerfile
The Flask application is containerized using a lightweight Python base image.

### Build Docker Image
```bash
docker build -t flask-mongo-app .


## Autoscaling Results

### Horizontal Pod Autoscaler Behavior

To test autoscaling, high traffic was generated against the Flask service using a load generator pod.

#### HPA Status During High Load
The HPA observed CPU utilization exceeding the 70% threshold and automatically increased the number of Flask replicas.

#### Pods Scaled Up
As traffic increased, the number of Flask application pods scaled from the minimum of 2 replicas to higher replicas.


#### Scale Down After Load Removal
Once the load generator was stopped, CPU usage dropped and the HPA gradually scaled the pods back to the minimum replica count.

