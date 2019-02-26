# **`users_table`**

|    Column Name    | Data Type |                 Details                  |
|:-----------------:|:---------:|:----------------------------------------:|
|        `id`       |  integer  |       not null, primary key              |
|      `email`      |   string  | not null, primary key unique and indexed |
|    `first_name`   |   string  |              not null                    |
|    `last_name`    |  string   |              not null                    |
| `password_digest` |  string   |              not null                    |
|  `session_token`  |  string   |    not null, unique and indexed          |
|    `created_at`   |  datetime |              not null                    |
|    `update_at`    |  datetime |              not null                    |



# **`listings_table`**

|   Column Name   | Data Type | Details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `owner_id`      | integer   | not null, foreign key, indexed |
| `title`         | string    | not null                       |
| `address`       | string    | not null, unique               |
| `city`          | string    | not null, indexed              |
| `state`         | string    | not null                       |
| `zip`           | integer   | not null                       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* `owner_id` refers to the user(`user_id`) that created that listing

# **`amenities_table`**

|   Column Name   | Data Type | Details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `listing_id`    | integer   | not null, primary key          |
| `num_rooms`     | integer   | not null                       |
| `num_bathrooms` | integer   | not null                       |
| `available`     | boolean   | not null                       |
| `price`         | integer   | not null                       |
| `description`   | text      | not null                       |
| `private_room`  | boolean   | not null                       |
| `house`         | boolean   | not null                       |
| `washer`        | boolean   | not null                       |
| `dryer`         | boolean   | not null                       |
| `parking_spot`  | boolean   | not null                       |
| `tv`            | boolean   | not null                       |
| `wifi`          | boolean   | not null                       |
| `ac`            | boolean   | not null                       |
| `kitchen`       | boolean   | not null                       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* `listing_id` refers to the listing `id` in the `listings_table` 

# **`bookings_table`**

|   Column Name   | Data Type | Details               |
|-----------------|-----------|-----------------------|
|  `id`           | integer   | not null, primary key |
|  `listing_id`   | integer   | not null, foreign key |
|  `renter_id`    | integer   | not null, foreign key |
|  `trip_start`   | datetime  | not null              |
|  `trip_end`     | datetime  | not null              |
|  `num_of_guests`| integer   | not null              |
|  `create_at`    | datetime  | not null              |

* `renter_id` refers to the user(`user_id`) that is booking the listing referred to as `listing_id`

# **`photos_table`**

|  Column Name  | Data Type |  Details                |
|---------------|-----------|-------------------------|
| `id`          | integer   | not null indexed unique |
| `listings_id` | integer   | not null indexed        |
| `image_url`   | string    | not null                |
| `title`       | string    | not null                |
| `created_at`  | datetime  | not null                |
| `updated_at`  | datetime  | not null                |

* `listing_id` refers to the `id` from the listing table and links photos to the appropriate listing

# **`reviews_table`**

|  Column Name  | Data Type | Details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `listing_id`  | integer   | not null, foreign key |
| `user_id`     | integer   | not null, foreign key |
| `body`        | text      | not null              |
| `star_review` | integer   | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* `listing_id` refers to the `listing_table` `id`
* `user_id` refers to the user(`user_table`) leaving a review on the listing

