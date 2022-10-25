db image:
![redditdb](https://user-images.githubusercontent.com/101781631/197835002-747cf19e-62a7-4e4a-87ad-c5ab13076afe.png)



### Users
| Column name  | Column type | Constraints |
| ------------ | ----------- | ----------- |
| id | int | primary key |
| username | varchar | not null |
| hashedPassword | varchar | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

### Communities
| Column name  | Column type | Constraints |
| ------------ | ----------- | ----------- |
| id | int | primary key |
| name | varchar | not null |
| description | varchar | not null |
| owner_id | int | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

### Community followers
| Column name  | Column type | Constraints |
| ------------ | ----------- | ----------- |
| id | int | primary key |
| community_id | int | not null |
| user_id | int | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

### Posts
| Column name  | Column type | Constraints |
| ------------ | ----------- | ----------- |
| id | int | primary key |
| title | varchar | not null |
| content | varchar | not null |
| poster_id | int | not null |
| community_id | int | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

### Comments
| Column name  | Column type | Constraints |
| ------------ | ----------- | ----------- |
| id | int | primary key |
| content | varchar | not null |
| commenter_id | int | not null |
| post_id | int | not null |
| parent_id | int | |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

### Votes
| Column name  | Column type | Constraints |
| ------------ | ----------- | ----------- |
| id | int | primary key |
| vote | boolean | not null |
| user_id | int | not null |
| parent_type | varchar | not null |
| parent_id  | int | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |