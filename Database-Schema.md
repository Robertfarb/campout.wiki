# Database Schema
# `users`
| column name       | data type    | details                        |
|-------------------|--------------|--------------------------------|
| `id`              | integer      | primary key, not null, indexed |
| `username`        | string       | not null, indexed              |
| `avatar_url`      | string       | not null                       |
| `first_name`      | string       | not null                       |
| `last_name`       | string       | not null                       |
| `email`           | string       | not null, unique, indexed      |
| `zip_code`        | integer      | not null                       |
| `password_digest` | string       | not null                       |
| `session_token`   | string       | not null, indexed, unique      |
| `created_at`      | datetime     | not null                       |
| `updated_at`      | datetime     | not null                       |

* index on id, unique: true
* index on session_token, unique: true

# `listings`
| column name       | data type    | details                        |
|-------------------|--------------|--------------------------------|
| `id`              | integer      | primary key, not null, indexed |
| `title`           | string       | not null                       |
| `host_id`         | string       | not null, indexed, foreign key | 
| `description`     | text         | not null                       |
| `icon_url`        | string       | not null                       |
| `address`         | string       | not null                       |
| `long`            | float        | not null                       |
| `lat`             | float        | not null                       |
| `price_daily`     | integer      | not null                       |
| `is_glamping`     | boolean      | not null                       |
| `is_private`      | boolean      | not null                       |
| `pet_friendly`    | boolean      | not null                       |
| `is_toilets`      | boolean      | not null                       |
| `max_capacity`    | integer      | not null                       |
| `has_showers`     | string       | not null                       |
| `checkin_after`   | string       | not null                       |
| `checkout_before` | string       | not null                       |
| `created_at`      | datetime     | not null                       |
| `updated_at`      | datetime     | not null                       |

* foreign key host_id references `uesrs` table

# `activities`
| column name       | data type    | details                        |
|-------------------|--------------|--------------------------------|
| `id`              | integer      | primary key, not null, indexed |
| `hiking`          | boolean      | not null                       |
| `biking`          | boolean      | not null                       |
| `swimming`        | boolean      | not null                       |
| `fishing`         | string       | not null                       |
| `climbing`        | string       | not null                       |
| `surfing`         | string       | not null                       |
| `skiing`          | string       | not null                       |
| `created_at`      | datetime     | not null                       |
| `updated_at`      | datetime     | not null                       |

* index on id, unique: true
* index on host_id, unique: true, foreign_key references `users` table

# `listing_activities`
| column name       | data type    | details                        |
|-------------------|--------------|--------------------------------|
| `id`              | integer      | primary key, not null, indexed |
| `listing_id`      | integer      | not null, foreign_key, indexed |
| `activity_id`     | integer      | not null, foreign_key, indexed |
| `created_at`      | datetime     | not null                       |
| `updated_at`      | datetime     | not null                       |

* index on id, unique: true
* index on [listing_id, activity_id] unique: true, foreign_key
* foreign_key listing_id references `listings` table
* foreign_key activity_id references `activities` table


# `listing_photos`
| column name       | data type    | details                        |
|-------------------|--------------|--------------------------------|
| `id`              | integer      | primary key, not null, indexed |
| `listing_id`      | integer      | not null, foreign_key, indexed |
| `img_url`         | string       | not null                       |
| `created_at`      | datetime     | not null                       |
| `updated_at`      | datetime     | not null                       |

* index on id, unique: true
* index on listing_id, unique: true, foreign_key references `listings` table

# `bookings`
| column name       | data type    | details                        |
|-------------------|--------------|--------------------------------|
| `id`              | integer      | primary key, not null, indexed |
| `guest_id`        | integer      | not null, foreign_key, indexed |
| `listing_id`      | integer      | not null, foreign_key, indexed |
| `check_in`        | date         | not null                       |
| `check_out`       | date         | not null                       |
| `total_price`     | integer      | not null                       |
| `total_guests`    | integer      | not null                       |
| `created_at`      | datetime     | not null                       |
| `updated_at`      | datetime     | not null                       |

* index on id, unique: true
* index on guest_id, unique: true, foreign_key references `users` table
* index on listing_id, unique: true, foreign_key references `listings` table

# `reviews`
| column name       | data type    | details                        |
|-------------------|--------------|--------------------------------|
| `id`              | integer      | primary key, not null, indexed |
| `user_id`         | integer      | not null, foreign_key, indexed |
| `listing_id`      | integer      | not null, foreign_key, indexed |
| `review_body`     | text         | not null                       |
| `created_at`      | datetime     | not null                       |
| `updated_at`      | datetime     | not null                       |

* index on id, unique: true
* index on user_id, unique: true, foreign_key references `users` table
* index on listing_id, listing_id, unique: true, foreign_key references `listings` table