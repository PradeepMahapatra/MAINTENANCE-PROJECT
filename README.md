# Database Design

This folder contains the database design and documentation for the **Maintenance Marketplace** project.

## Contents

* **schema.dbml** – Source file for the database schema written in DBML.
* **er-diagram.png** – Visual Entity Relationship (ER) diagram generated from the DBML schema.

## Overview

The database is designed using a normalized relational model for the MVP (Minimum Viable Product).

### Core Entities

* User
* Client
* Technician
* Category
* Job

## Relationships

* One **User** can have one **Client** profile.
* One **User** can have one **Technician** profile.
* One **Client** can create many **Jobs**.
* One **Technician** can be assigned many **Jobs**.
* One **Category** can contain many **Jobs**.

This schema serves as the foundation for the Spring Boot backend and PostgreSQL database implementation.
