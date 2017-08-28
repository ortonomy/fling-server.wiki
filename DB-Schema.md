# PostgreSQL Schema
Here's the proposed schema for building your own flingapp on PostgreSQL. Feel free to suggest modifications or improvements

```
CREATE EXTENSION pgcrypto;
CREATE SCHEMA IF NOT EXISTS flingapp;
  
/* an organization that is using flingapp */
CREATE TABLE flingapp.organizations(  
   id UUID PRIMARY KEY NOT NULL DEFAULT gen_random_uuid(),
   name TEXT NOT NULL DEFAULT 'Unknown',
   admin: uuid REFERENCES flingapp.users(id) ON DELETE RESTRICT;
);

/* our core app users */
CREATE TABLE flingapp.users(  
   id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
   firstName TEXT DEFAULT 'Jane',
   lastName TEXT DEFAULT 'Doe',
   email TEXT DEFAULT 'name@example.com' UNIQUE,
   password TEXT NOT NULL,
   admin BOOLEAN DEFAULT false
);

/* many-to-many mapping of organization to users */
CREATE TABLE flingapp.user_org_map(  
   id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
   organization UUID REFERENCES flingapp.organizations(id),
   user UUID REFERENCES flingapp.users(id),
   PRIMARY KEY(organization, user)
);

/* core data entity */
CREATE TABLE flingapp.freelancers(  
   id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
   firstName TEXT DEFAULT 'John',
   lastName TEXT DEFAULT 'Doe',
   isNS BOOLEAN NOT NULL DEFAULT true,
   location TEXT REFERENCES flingapp.country(id),
   timezone TEXT REFERENCES flingapp.timezones(timezone)
);

/* roles for any freelancers within your organization */
CREATE TABLE flingapp.freelancer_roles(  
   id UUID DEFAULT gen_random_uuid(),
   role TEXT NOT NULL UNIQUE
);

/* many-to-many mapping between freelancers and roles within your org */
CREATE TABLE flingapp.freelancer_role_map(  
   id UUID DEFAULT gen_random_uuid(),
   role TEXT REFERENCES flingapp.freelancer_roles(role),
   freelancer UUID NOT NULL REFERENCES flingapp.freelancers(id),
   PRIMARY KEY (role, freelancer)
);

/* languages that the freelancer can deploy */
CREATE TABLE flingapp.languages(  
   id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
   language TEXT NOT NULL UNIQUE
);

/* many-to-many mapping between languages and freelancers */
CREATE TABLE flingapp.freelancer_languages_map(  
   id UUID DEFAULT gen_random_uuid(),
   language TEXT NOT NULL REFERENCES flingapp.languages(language),
   freelancer UUID NOT NULL REFERENCES flingapp.freelancers(id),
   PRIMARY KEY(language, freelancer)
);

/* freelancer location */
CREATE TABLE flingapp.country(  
   id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
   country TEXT NOT NULL UNIQUE
);

/* freelancer timezones */
CREATE TABLE flingapp.timezones(  
   id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
   timezone TEXT NOT NULL UNIQUE
);


/* freelancer employment status */
CREATE TABLE flingapp.employment_status(  
   id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
   status TEXT NOT NULL UNIQUE
);


/* many-to-many mapping of freelancer and employment status */
CREATE TABLE flingapp.freelancer_employment_status_map(  
   id UUID DEFAULT gen_random_uuid(),
   status TEXT NOT NULL REFERENCES flingapp.employment_status(status),
   freelancer UUID NOT NULL REFERENCES flingapp.freelancers(id),
   PRIMARY KEY(status, freelancer)
);

... more to come
```



# PostgraphQL Type definitions 

````
type Organization {
  id: String!
  admin: User @relation(name:"Admin")
  name: String!
  users: [User] @relation(name:"Users")
  freelancers: [Freelancer] @relation(name:"Freelancers")
  projects: [Project] @relation(name: "Projects")
}

type User {
  id: String!
  name: String!
  email: String!
  password: String!
  admin: boolean! @default(value:false)
  reviews: [Review] @relation(name:"Reviews")
  comments: [Comment] @relation(name:"Comments")
  organizations: [Organization] @relation(name:"Organizations")
}

type Freelancer { 
  id: String!
  firstname: String!
  lastname: String!
  fulltime: boolean! @default(value:false)
  email: String
  phone: String
  date_joined: Datetime!
  date_updated: Datetime!
  current_role: Role! @relation(name:"Role")
  active: bool! @default(value:true)
  hours: Int
  rate: Float
  availability: ???
  timezone: String!
  past_roles: [Role] @relation(name:"PastRoles")
  reviews: [Review] @relation(name:"Reviews")
  comments: [Comment] @relation(name:"Comments")
}

type Project {
  id: String!
  date_opened: Datetime!
  date_completed: Datetime
  active: Boolean! @default(value:false)
  description: String
  freelancers: [Freelancer] @relation(name:"Freelancers")
  reviews: [Review] @relation(name:"Reviews")
  comments: [Comment] @relation(name:"Comments")
  users: [User] @relation(name:"Users")
}

type Review {
  id: String!
  date_submitted: Datetime
  date_updated: Datetime
  stars: Int!
  review: String!
  project: Project @relation(name:"Project")
  freelancer: Freelancer @relation(name:"Freelancer")
}

type Comment {
  id: String!
  date_submitted: Datetime!
  date_updated: Datetime
  author_id: uuid
  title: String!
  body: String!
  author: User @relation(name:"User")
  freelancer: Freelancer @relation(name:"Freelancer")
  project: Project @relation(name:"Project")
}

type Role {
  id: String!
  title: String!
  rate: Int
  date_started: Datetime
  date_ended: Datetime
  user: User @relation(name:"User")
}

````