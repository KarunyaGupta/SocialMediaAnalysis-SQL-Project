# Social Media Analysis SQL Project

This project simulates a social media platform's backend using SQL. It includes user management, posts, messaging, followers, and comments, along with a variety of analytical queries.

## Database Schema

- **Users**: Stores user information.
- **Posts**: Stores user posts, including text, images, and engagement metrics.
- **Messages**: Stores direct messages between users.
- **Followers**: Models user relationships (followers/following).
- **Comments**: Stores comments on posts.

## Example Tables

| Table      | Description                        |
|------------|------------------------------------|
| Users      | User profiles and registration     |
| Posts      | User posts and engagement          |
| Messages   | Direct messages between users      |
| Followers  | Follower/following relationships   |
| Comments   | Comments on posts                  |

## Example Analytical Queries

- List users and their post counts (including users with zero posts)
- Top 3 users by total likes
- Users who have both posted and received messages
- Most recent message sent to each user
- Mutual followers
- All comments for a given post

## Getting Started

1. Run the SQL script `socialMedia.sql` in your MySQL environment.
2. Explore the schema and run the provided queries for insights.

## Sample Query

```sql
-- Find mutual followers (users who follow each other)
SELECT U1.Username AS UserA, U2.Username AS UserB
FROM Followers F1
JOIN Followers F2 ON F1.follower_id = F2.following_id AND F1.following_id = F2.follower_id
JOIN Users U1 ON F1.follower_id = U1.User_id
JOIN Users U2 ON F1.following_id = U2.User_id
WHERE U1.User_id < U2.User_id;
```

## Author

- Project by Karunya Gupta
