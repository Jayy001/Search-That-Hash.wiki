1. Git Clone the repo
2. Find this file:
https://github.com/bee-san/HashSearch/blob/main/src/searcher.py

Now copy this template:

```python
class <NAME>:
    supports = set(<FILL_OUT>)

    def crack(hashvalue, hashtype):
        <API_HERE>
```

Fill out the name with the name of the service, supports is a set of strings where each string is the hash type it supports, and `crack` is the API call to make it happen.

For example, here's one from our source code:

```python
class nitrxgen:
    supports = set("md5")

    def crack(hashvalue, hashtype):
        response = requests.get('https://www.nitrxgen.net/md5db/' + hashvalue, verify=False).text
        if response:
            return response
        else:
            return False
```

Now to make your searcher work, add it to the `Searcher` class right at the top. Call the name of your class, and then instantiate it with `()`

```python
class Searcher:
    """
    Searches APIs and Google for your hash
    """
    searchers = [hashtoolkit(), nitrxgen(), md5crypt()]
```

```Hash_input = namedtuple("Hash_input", "text hash_type api_keys")```