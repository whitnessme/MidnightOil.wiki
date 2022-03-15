![Midnight Oil database diagram](https://user-images.githubusercontent.com/89945390/158429286-78f1dfa0-c6ce-42c9-9682-972035474fb6.png)
## Users
| Column Name | Datatype  | Details |
|--|--| -- |
| username | string | not null, unique |
| full_name | string | not null |
| email | string | not null, unique |
| hashed_password | string | not null |
| created_at | datetime | not null default now|
| updated_at | datetime | not null default now|

## Decks
| Column Name | Datatype  | Details |
|--|--| -- |
| owner_id | int | not null, ref User id |
| user_id | int | not null, ref User id |
| share | boolean | not null, default false |
| name | string | not null |
| about | text | |
| last_study_date | date | |
| size | int | default 0 |
| points | int | default 0 |
| created_at | datetime | not null default now|
| updated_at | datetime | not null default now|

## Cards
| Column Name | Datatype  | Details |
|--|--| -- |
| deck_id | int | not null, ref Deck id |
| front | text | not null |
| back | text | not null |
| seen | boolean | not null, default false |
| curr_rating | int | |
| created_at | datetime | not null default now |
| updated_at | datetime | not null default now|

## Study_Sessions
| Column Name | Datatype  | Details |
|--|--| -- |
| deck_id | int | not null, ref Deck id |
| round_count | int | not null, default 0 |
| flips_count | int | not null, default 0 |
| one_count | int | not null, default 0 |
| two_count | int | not null, default 0 |
| three_count | int | not null, default 0 |
| four_count | int | not null, default 0 |
| five_count | int | not null, default 0 |
| created_at | datetime | not null default now |
| updated_at | datetime | not null default now |