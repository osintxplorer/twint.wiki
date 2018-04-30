# Twint Module

## Install
- `pip3 install twint`

## Functions

- `twint.Search()` - Fetch Tweets using the search filters (Normal).
- `twint.Followers()` - Fetch a Twitter user's followers.
- `twint.Following()` - Fetch who follows a Twitter user.
- `twint.Favorites()` - Fetch Tweets a Twitter user has liked.

## Configuring Options

```python
Username (str)
User_id (str)
Search (str)
Geo (str)
Location (bool)
Near (str)
Lang (str)
Output (str)
Elasticsearch (str)
Timedelta (int)
Year (str)
Since (str)
Until (str)
Fruit (bool)
Verified (bool)
Store_csv (bool)
Store_json (bool)
Show_hashtags (bool)
Tweets_only (bool)
Users_only (bool)
Limit (int)
Count (bool)
Stats (bool)
Database (str)
To (str)
All (str)
Debug (bool)
Format (str)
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

## Example
```python
import twint

c = twint.Config()
# equivalent to `-s` bitcoin
c.Search = "bitcoin"
# Custom output format
c.Format = "Tweet id: {id} | Username: {username}"

twint.Search(c)
```