# Twint Module

## Functions

- `twint.Search` - Fetch Tweets using the search filters (Normal).
- `twint.Followers` - Fetch a Twitter user's followers.
- `twint.Following` - Fetch who follows a Twitter user.
- `twint.Favorites` - Fetch Tweets a Twitter user has liked.

## Configuring Options

```python
Username (str)
User_id (str)
Search (str)
Geo (str)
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