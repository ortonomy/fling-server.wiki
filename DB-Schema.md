# DB Schema for Postgres/Postgraphql Database

## Table: Users
has_many: projects

has_many: freelancers

has_many: comments

* user_id: int
* name: text
* email: text


## Table: Freelancers
has_many: projects

has_many: reviews

has_many: comments

* firstname: text
* lastname: text
* fulltime: bool
* email: text
* phone: int
* date_joined: timestamp
* date_updated: timestamp
* role: text
* active: bool
* hours: int
* rate: int

## Table: Reviews
* project_id
* freelancer_id
* user_id
* date_submitted: timestamp
* date_updated: timestamp
* stars: int
* review: text

## Table: 