# CLI

`twint -u username --elasticsearch "protocol://hostname:port"`, where usually `protocol` is `https` or `http` (it depends by your setup).

# Scripts

```python
import twint

c = twint.Config()
c.Username = "target"
c.Elasticsearch = "protocol://hostname:port"

twint.run.Search(c)
```

Other functions such as `.Lookup` and `.Followers` can be used as well. It's highly suggest to read some documentation about the Elastic Stack.