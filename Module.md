# Twint Module

## Install
- `pip3 install twint`
- `pip3 install --user --upgrade -e git+https://github.com/twintproject/twint.git@origin/master#egg=twint`
- clone the repository, move in to the directory and run `python setup.py install`

## Main Functions

- `twint.run.Search()` - Fetch Tweets using the search filters (Normal);
- `twint.run.Followers()` - Fetch a Twitter user's followers;
- `twint.run.Following()` - Fetch who follows a Twitter user;
- `twint.run.Favorites()` - Fetch Tweets a Twitter user has liked;
- `twint.run.Profile()` - Fetch Tweets from a user's profile (Includes retweets);
- `twint.run.Lookup()` - Fetch informations from a user's profile (bio, location, etc.).

## Configuration Options

```
Variable             Type       Description
--------------------------------------------
Username             (string) - Twitter user's username
User_id              (string) - Twitter user's user_id
Search               (string) - Search terms
Geo                  (string) - Geo coordinates (lat,lon,km/mi.)
Location             (bool)   - Set to True to attempt to grab a Twitter user's location (slow).
Near                 (string) - Near a certain City (Example: london)
Lang                 (string) - Compatible language codes: https://github.com/twintproject/twint/wiki/Langauge-codes
Output               (string) - Name of the output file.
Elasticsearch        (string) - Elasticsearch instance
Timedelta            (int)    - Time interval for every request (days)
Year                 (string) - Filter Tweets before the specified year.
Since                (string) - Filter Tweets sent since date, works only with twint.run.Search (Example: 2017-12-27).
Until                (string) - Filter Tweets sent until date, works only with twint.run.Search (Example: 2017-12-27).
Email                (bool)   - Set to True to show Tweets that _might_ contain emails.
Phone                (bool)   - Set to True to show Tweets that _might_ contain phone numbers.
Verified             (bool)   - Set to True to only show Tweets by _verified_ users
Store_csv            (bool)   - Set to True to write as a csv file.
Store_json           (bool)   - Set to True to write as a json file.
Custom               (dict)   - Custom csv/json formatting (see below).
Show_hashtags        (bool)   - Set to True to show hashtags in the terminal output.
Limit                (int)    - Number of Tweets to pull (Increments of 20).
Count                (bool)   - Count the total number of Tweets fetched.
Stats                (bool)   - Set to True to show Tweet stats in the terminal output.
Database             (string) - Store Tweets in a sqlite3 database.
To                   (string) - Display Tweets tweeted _to_ the specified user.
All                  (string) - Display all Tweets associated with the mentioned user.
Debug                (bool)   - Store information in debug logs.
Format               (string) - Custom terminal output formatting.
Essid                (string) - Elasticsearch session ID.
User_full            (bool)   - Set to True to display full user information. By default, only usernames are shown.
Profile_full         (bool)   - Set to True to use a slow, but effective method to enumerate a user's Timeline.
Store_object         (bool)   - Store tweets/user infos/usernames in JSON objects.
Store_pandas         (bool)   - Save Tweets in a DataFrame (Pandas) file.
Pandas_type          (string) - Specify HDF5 or Pickle (HDF5 as default).
Pandas               (bool)   - Enable Pandas integration.
Index_tweets         (string) - Custom Elasticsearch Index name for Tweets (default: twinttweets).
Index_follow         (string) - Custom Elasticsearch Index name for Follows (default: twintgraph).
Index_users          (string) - Custom Elasticsearch Index name for Users (default: twintuser).
Index_type           (string) - Custom Elasticsearch Document type (default: items).
Retries_count        (int)    - Number of retries of requests (default: 10).
Resume               (string) - Resume from the latest scraped tweet ID, specify the filename that contains the ID.
Images               (bool)   - Display only Tweets with images.
Videos               (bool)   - Display only Tweets with videos.
Media                (bool)   - Display Tweets with only images or videos.
Replies              (bool)   - Display replies to a subject.
Pandas_clean         (bool)   - Automatically clean Pandas dataframe at every scrape.
Lowercase            (bool)   - Automatically convert uppercases in lowercases.
Pandas_au            (bool)   - Automatically update the Pandas dataframe at every scrape.
Proxy_host           (string) - Proxy hostname or IP.
Proxy_port           (int)    - Proxy port.
Proxy_type           (string) - Proxy type.
Tor_control_port     (int)    - Tor control port.
Tor_control_password (string) - Tor control password (not hashed).
Retweets             (bool)   - Get retweets done by the user.
Hide_output          (bool)   - Hide output.
Popular_tweets       (bool)   - Scrape popular tweets, not most recent (default: False).
Skip_certs           (bool)   - Skip certs verification for Elasticsearch, useful for SSC (default: False).
Native_retweets      (bool)   - Filter the results for retweets only (warning: a few tweets will be returned!).
Min_likes            (int)    - Filter the tweets by minimum number of likes.
Min_retweets         (int)    - Filter the tweets by minimum number of retweets.
Min_replies          (int)    - Filter the tweets by minimum number of replies.
Links                (string) - Include or exclude tweets containing one o more links. If not specified you will get both tweets that might contain links or not. (please specify `include` or `exclude`)
Source               (string) - Filter the tweets for specific source client. (example: `--source "Twitter Web Client"`)
Members_list         (string) - Filter the tweets sent by users in a given list.
Filter_retweets      (bool)   - Exclude retweets from the results.
```

## How To Resume
Twint will save the latest `min_position` to a file, it will automatically resume from the stored id if the file is  specified. If `history_ids.txt` does not exist, a new one will created and there will be saved the latest scraped tweet ID

```python
import twint

c = twint.Config()
c.Username = "target"
c.Resume = "history_ids.txt"

twint.run.Search(c)
```


## Custom Formatting

You can have Twint output with your own custom format.

### Custom formatting options

#### With Search, Profile, Favorites:
```
- {id}
- {conversation_id}
- {created_at}
- {date}
- {time}
- {timezone}
- {user_id}
- {username}
- {name}
- {place}
- {tweet}
- {mentions}
- {urls}
- {photos}
- {replies_count}
- {retweets_count}
- {likes_count}
- {hashtags}
- {cashtags}
- {link}
- {retweet}
- {quote_url}
- {video}
- {user_rt_id}
- {near}
- {geo}
```

#### With Followers, Following:
```
- {id}
- {name}
- {username}
- {bio}
- {location}
- {url}
- {join_date}
- {join_time}
- {tweets}
- {following}
- {followers}
- {likes}
- {media}
- {private}
- {verified}
- {avatar}
```

### Formatting the output

```python
#!/usr/bin/python3
import twint

c = twint.Config()
# equivalent to `-s` bitcoin
c.Search = "bitcoin"
# Custom output format
c.Format = "Tweet id: {id} | Username: {username}"

twint.run.Search(c)
```

```python
#!/usr/bin/python3
import twint

c = twint.Config()
c.Username = "twitter"
c.User_full = True
c.Format = "Username: {username} | Bio: {bio} | Url: {url}"

twint.run.Followers(c)
```

### Custom CSV/JSON Formatting

#### First thing first
`config.Custom` is a JSON dict with `tweets` and `user` as keys, and with the proper attributes as values.

#### With Search, Profile, Favorites (`config.Custom['tweets']`):
```
- id
- conversation_id
- created_at
- date
- time
- timezone
- user_id
- username
- name
- place
- tweet
- mentions
- urls
- photos
- replies_count
- retweets_count
- likes_count
- hashtags
- cashtags
- link
- retweet
- quote_url
- video
- user_rt_id
- near
- geo
```

#### With Followers, Following:
```
- id
- name
- username
- bio
- location
- url
- join_date
- join_time
- tweets
- following
- followers
- likes
- media
- private
- verified
- profile_image_url
- background_image
```

In this example Twint will create a directory named "twitter" and will save tweets in `tweets.csv`. For every tweet will be stored only the **id** of every tweet.

```python
#!/usr/bin/python3
import twint

c = twint.Config()

c.Username = "twitter"
c.Store_csv = True
# CSV Fieldnames
c.Custom["tweet"] = ["id"]
# Name of the directory
c.Output = "twitter"

twint.run.Search(c)
```

In this example Twint will create one file called `users.csv` and will store **only** the bio of the scraped users.

```python
#!/usr/bin/python3
import twint

c = twint.Config()
c.Username = "twitter"
c.Store_json = True
c.Custom["user"] = ["bio"]
c.User_full = True
c.Output = "users.csv"

twint.run.Followers(c)
```

## Fetch information from a user's profile

```python
import twint

c = twint.Config()
c.Username = "twitter"

twint.run.Lookup(c)
```

## Save data (tweets, users, ...) in lists (RAM)

### Tweets

```python
import twint

c = twint.Config()

c.Username = 'noneprivacy'
c.Limit = 10
c.Store_object = True

twint.run.Search(c)
tweets = twint.output.tweets_list
```

Or you can just specify which list to store tweets in:

```python
import twint

tweets = []

c = twint.Config()

c.Username = 'noneprivacy'
c.Limit = 10
c.Store_object = True
c.Store_object_tweets_list = tweets

twint.run.Search(c)
# now 'tweets' contains the tweets
# twint.output.tweets_list` is empty
```
In both cases, `tweets` is a list.

### Following/Followers

```python
import twint

c = twint.Config()

c.Username = 'noneprivacy'
c.Limit = 10
c.Store_object = True

twint.run.Followers(c)
followers = twint.output.follows_list
```
Where `twint.output.follows_list` is a list

### Users' info

```python
import twint

c = twint.Config()

c.Username = 'noneprivacy'
c.Limit = 10
c.Store_object = True
c.User_full = True

twint.run.Followers(c)
users = twint.output.users_list
```

Here `users` is a list of `twint.user.user` class elements.

## Fetch Tweets from a user's profile (Includes some retweets)

Please note that fields like `config.Since` and `config.Until` can't be applied here. `config.Limit`, `config.Elasticsearch` and others can still be applied. In general, arguments for the search, so since, until, media images, videos, since, year, until, timedelta, can't be applied here.

```python
import twint

c = twint.Config()
c.Username = "twitter"

twint.run.Profile(c)
```

## Other examples

### 1 - Return tweets sent by an user that contain links

#### CLI
`twint -u username --links include`

#### Script
```python
import twint

c = twint.Config()
c.Username = "username"
c.Links = "include"

twint.run.Search(c)
```

### 2 - Return tweets sent by an user that used the web client

#### CLI
`twint -u username --source "Twitter Web Client"`

#### Script
```python
import twint

c = twint.Config()
c.Username = "username"
c.Source = "Twitter Web Client"

twint.run.Search(c)
```

### 3 - Return tweets containg a specific keyword and that have at least 5 liks

#### CLI
`twint -s keyword --min-likes 5`

#### Script
```python
import twint

c = twint.Config()
c.Search = "keyword"
c.Min_likes = 5

twint.run.Search(c)
```

### 4 - Return tweets containg a specific keyword, that have at least 5 likes and that are part of a given users list

#### CLI
`twint -s keyword --min-likes 5 --members-list "ph055a/osint"`

#### Script
```python
import twint

c = twint.Config()
c.Search = "keyword"
c.Min_likes = 5
c.Members_list = "ph055a/osint"

twint.run.Search(c)
```