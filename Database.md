### User Table:

- id (int, primary key)
- username (string, length 255)
- first_name (string, length 255)
- last_name (string, length 255)
- email (string, length 255)
- password (string, length 255)
- date_of_birth (date)
- profile_picture (string, length 255, nullable)
- created_at (datetime_immutable)
- updated_at (datetime_immutable, nullable)


### Post Table:

- id (int, primary key)
- title (string, length 255)
- content (text)
- author_id (int, foreign key referencing User.id, many-to-one relationship)
- created_at (datetime)
- updated_at (datetime, nullable)


### Comment Table:

- id (int, primary key)
- user_id (int, foreign key referencing User.id, many-to-one relationship)
- post_id (int, foreign key referencing Post.id, many-to-one relationship)
- content (text)
- created_at (datetime_immutable)
- updated_at (datetime_immutable, nullable)


### Notification Table:

- id (int, primary key)
- user_id (int, foreign key referencing User.id, many-to-one relationship)
- content (text)
- is_read (boolean)
- created_at (datetime_immutable)
- updated_at (datetime_immutable, nullable)


### Friendship Table
- id (int, primary key)
- user1_id (int, foreign key referencing User.id, one-to-one relationship)
- user2_id (int, foreign key referencing User.id, one-to-one relationship)
- status (enum: pending, accepted, declined)
- created_at (datetime)
- updated_at (datetime)

### Admin Table
- id (int, primary key)
- id_user (int, foreign key referencing User.id, one-to-one relationship)
- isAdmin (boolean)
