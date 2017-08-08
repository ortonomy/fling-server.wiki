# DB Schema for Postgres/Postgraphql Database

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
  past_roles: Role @relation(name:"PastRoles")
  reviews: Review @relation(name:"Reviews")
  comments: Comment @relation(name:"Comments")
}

type Project {
  id: String!
  date_opened: Datetime
  date_completed: Datetime
  active: Boolean! @default(value:false)
  description: String
  freelancers: Freelancer @relation(value:"Freelancers")
  reviews: Review @relation(value:"Reviews")
  comments: Comment @relation(value:"Comments")
  users: User @relation(value:"Users")
}

type Reviews {
#### [has one: Project, has many: Freelancers, Reviews, Comments]
  id: String!
  date_submitted: Datetime
  date_updated: Datetime
  stars: Int
  review: String
}

type Comment {
  id: uuid
  date_submitted: timestamp
  date_updated: timestamp
  author_id: uuid
  title: text
  body: text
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