## Options
Command|Usage
-------|-----------
`-u`, `--username`|The user's Tweets you want to scrape.
`-s`, `--search`|Search for Tweets containing this word or phrase.
`-g`, `--geo`|Retrieve tweets by geolocation. Format of the argument is lat,lon,range(km or mi).
`--location`|Show user's location (Experimental).
`--near`|Near a specified city.
`-o`, `--output`|Save output to a file.
`-l` ,`--lang`|Search for Tweets in a specific language (See [language codes](https://github.com/haccer/twint/wiki/Langauge-codes))
`-es`, `--elasticsearch`|Output to Elasticsearch
`-t`, `--timedelta`|Time interval for every request
`--year`|Filter Tweets before the specified year. 
`--fruit`|Display Tweets with "low-hanging-fruit".
`--tweets`|Display Tweets only.
`--verified`|Display Tweets only from verified users (Use with `-s`).
`--users`|Display users only (Use with `-s`).
`--csv`|Write as a .csv file.
`--json`|Write as a .json file.
`--hashtags`|Extract hashtags.
`--userid`|Search from Twitter user's ID.
`--limit`|Number of Tweets to pull (Increments of 20).
`--count`|Display number Tweets scraped at the end of session.
`--stats`|Show number of replies, retweets, and likes.
`--database`|Store Tweets in a SQLite database
`--since`|Filter Tweets sent since date (Example: 2017-12-27).
`--until`|Filter Tweets sent until date (Example: 2017-12-27).
`--proxy-type`|The type of the proxy: Socks5, HTTP, etc.
`--proxy-host`|The proxy hostname or IP.
`--proxy-port`|The port of the proxy server.
`--essid`|Elasticsearch Session ID, use this to differentiate scraping sessions.
`--userlist`|Userlist from list or file.

If you would like to use Tor proxy, just type `--proxy-host tor` instead of `--proxy-host localhost --proxy-type socks5 --proxy-port 9050`.

`--userlist` arg will override `--username` arg.

## Low-Hanging Fruit
The `--fruit` feature will display Tweets that *might* contain sensitive info such as:
- Profiles from leaked databases (Myspace or LastFM)
- Email addresses
- Phone numbers
- Keybase.io profiles

## Basic Examples and Combos.
A few simple examples to help you understand the basics:

- `python3 twint.py -u username` - Scrape all the Tweets from *user*'s timeline.
- `python3 twint.py -u username -s pineapple` - Scrape all Tweets from the *user*'s timeline containing _pineapple_.
- `python3 twint.py -s pineapple` - Collect every Tweet containing *pineapple* from everyone's Tweets.
- `python3 twint.py -u username --year 2014` - Collect Tweets that were tweeted **before** 2014.
- `python3 twint.py -u username --since 2015-12-20` - Collect Tweets that were tweeted since 2015-12-20.
- `python3 twint.py -u username -o file.txt` - Scrape Tweets and save to file.txt.
- `python3 twint.py -u username -o file.csv --csv` - Scrape Tweets and save as a csv file.
- `python3 twint.py -u username --fruit` - Show Tweets with low-hanging fruit.
- `python3 twint.py -s "Donald Trump" --verified --users` - List verified users that Tweet about Donald Trump.
- `python3 twint.py -g="48.880048,2.385939,1km" -o file.csv --csv` - Scrape Tweets from a radius of 1km around a place in Paris and export them to a csv file.
- `python3 twint.py -u username -es localhost:9200` - Output Tweets to Elasticsearch
- `python3 twint.py -u username -o file.json --json` - Scrape Tweets and save as a json file.
- `python3 twint.py -u username --database tweets.db` - Save Tweets to a SQLite database.
- `python3 twint.py -u username --followers` - Scrape a Twitter user's followers.
- `python3 twint.py -u username --following` - Scrape who a Twitter user follows.
- `python3 twint.py -u username --favorites` - Collect all the Tweets a user has favorited.