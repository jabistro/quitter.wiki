![image](https://user-images.githubusercontent.com/97556168/177611334-7aa6e802-d286-472b-848c-fc93c6ef5855.png)

Table users {
  id int [pk, increment]
  handle varchar
  display_name varchar
  email varchar
  hashed_password varchar
  bio varchar
  created_at timestamp
  updated_at timestamp
}

Table queets {
  id int [pk]
  user_id int
  content varchar
  tag_id int
  created_at timestamp
  updated_at timestamp
}

Table relationships {
  id int [pk]
  follower_id int
  followed_id int
  created_at timestamp
  updated_at timestamp
}

Table comments {
  id int [pk]
  user_id int
  queet_id int
  content varchar
  tag_id int
  created_at timestamp
  updated_at timestamp
}

Table tags {
  id int [pk]
  content varchar
}

Table messages {
  id int [pk]
  sender_id int
  receiver_id int
  content varchar
  created_at timestamp
  updated_at timestamp
}

Ref: "users"."id" < "comments"."user_id"
Ref: "users"."id" < "queets"."user_id"
Ref: "users"."id" < "relationships"."follower_id"
Ref: "users"."id" < "relationships"."followed_id"
Ref: "queets"."id" < "comments"."queet_id"
Ref: "tags"."id" < "comments"."tag_id"
Ref: "tags"."id" < "queets"."tag_id"
Ref: "users"."id" < "messages"."sender_id"
Ref: "users"."id" < "messages"."receiver_id"