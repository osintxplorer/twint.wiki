# Twint Module

## Install
- `pip3 install twint`

## Functions

- `twint.Search()` - Fetch Tweets using the search filters (Normal).
- `twint.Followers()` - Fetch a Twitter user's followers.
- `twint.Following()` - Fetch who follows a Twitter user.
- `twint.Favorites()` - Fetch Tweets a Twitter user has liked.

## Configuring Options

```go
Username      (string)
User_id       (string)
Search        (string)
Geo           (string)
Location      (bool)
Near          (string)
Lang          (string)
Output        (string)
Elasticsearch (string)
Timedelta     (int)
Year          (string)
Since         (string)
Until         (string)
Fruit         (bool)
Verified      (bool)
Store_csv     (bool)
Custom_csv    ([]list)
Store_json    (bool)
Show_hashtags (bool)
Tweets_only   (bool)
Users_only    (bool)
Limit         (int)
Count         (bool)
Stats         (bool)
Database      (string)
To            (string)
All           (string)
Debug         (bool)
Format        (string)
```

## Example

```python
# Import the module
import twint

# Set up TWINT config
c = twint.Config()
c.Username = "now"
c.Search = "Fruit"

# Start search
twint.Search(c)
```

# Custom Formating

You can have Twint output with your own custom format.

## Custom formatting options
- {id}
- {date}
- {time}
- {user_id}
- {username}
- {timezone}
- {tweet}
- {hashtags}
- {location}
- {replies}
- {retweets}
- {likes}
- {link}

### Example
```python
import twint

c = twint.Config()
# equivalent to `-s` bitcoin
c.Search = "bitcoin"
# Custom output format
c.Format = "Tweet id: {id} | Username: {username}"

twint.Search(c)
```

## Custom CSV Formatting

The following should be used as fieldnames in a list:
- id
- date
- time
- timezone
- user_id
- username
- tweet
- replies
- retweets
- likes
- hashtags
- link

### Example
```python
#!/usr/bin/python3
import twint

c = twint.Config()

c.Username = "twitter"
c.Store_csv = True
# CSV Fieldnames
c.Custom_csv = ["id", "user_id", "username", "tweet"]
c.Output = "twitter.csv"
```