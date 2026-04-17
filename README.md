# assi Using Express & Sequelize

## Introduction to the Project

The project entails creating a Basic Backend Application using Node.js, Express.js, and MySQL with Sequelize. The project allows us to understand the following concepts

There are two primary models in the project:

### 1) Author
It is a model of the author which contains:
- id
- name
- email
- createdAt
- updatedAt

### 2) Book
It is a model of a book which contains:
- id
- title
- genre
- price
- authorId
- createdAt
- updatedAt

## Relationship between Tables

The following relationship has been created for this project:

- One **Author** can have many **Books**
- One **Book** belongs to one **Author**