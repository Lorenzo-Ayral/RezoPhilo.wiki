### User Table
- id (int, primary key)
- id_posts
- id_comments
- id_notifications
- username (string)
- first_name (string)
- last_name (string)
- email (string, unique)
- password (string, hashed)
- date_of_birth (date)
- profile_picture (string, path to the image)
- created_at (datetime)
- updated_at (datetime)

### Post Table
- id (int, primary key)
- id_user (int, foreign key referencing User.id, one-to-many relationship)
- content (text)
- picture (string, path to the image)
- created_at (datetime)
- updated_at (datetime)

### Comment Table
- id (int, primary key)
- id_user (int, foreign key referencing User.id, many-to-one relationship)
- id_post (int, foreign key referencing Post.id, many-to-one relationship)
- content (text)
- created_at (datetime)
- updated_at (datetime)

### Friendship Table
- id (int, primary key)
- id_user1 (int, foreign key referencing User.id, one-to-one relationship)
- id_user2 (int, foreign key referencing User.id, one-to-one relationship)
- status (enum: pending, accepted, declined)
- created_at (datetime)
- updated_at (datetime)

### Notification Table
- id (int, primary key)
- id_user (int, foreign key referencing User.id, many-to-one relationship)
- content (text)
- sent_at (datetime)
- is_read (boolean)
- created_at (datetime)
- updated_at (datetime)

### Admin Table
- id (int, primary key)
- id_user (int, foreign key referencing User.id, one-to-one relationship)
- isAdmin (boolean)
