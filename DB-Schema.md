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