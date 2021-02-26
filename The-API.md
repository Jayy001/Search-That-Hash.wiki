Import the API with:

```py
from search_that_hash import api
```

And then use it like:

```py
hashes = ["5d41402abc4b2a76b9719d911017c592"]
x = api.return_as_json(hashes)
```

The normal greppable API returns this:

```

{
	"8743b52063cd84097a65d1633f5c74f5": [{
		"hash_type": "md5",
		"plaintext": "password"
	}, {
		"possible_hash_types": {
			'MD2': {
				'John The Ripper Format': 'md2'
			},
			'MD5': {
				'Hashcat Mode': '0',
				'John The Ripper Format': 'raw-md5'
			}
		}
	}]
}
```

The key of the JSON object is the hash itself. If the hash did not crack it will return:

```
{"8743b52063cd84097a65d1633f5c74f5": "None"}
```

Otherwise it will return a dictionary containing the hash_type and the plaintext. As well as the possible hash types.

The bad side of this is that it takes a lot longer as it searches every site, this is what the "fast" API mode is for. As soon as it finds the plaintext it returns it as :

```{hash:plaintext}```

this reduces the time dramatically and only takes 1~2 seconds :)

# Fast vs Normal
* Fast does not return hash types (but when it's used in the CLI it does). This is a feature that we're working on.
* Normal searches every API and returns hash types.

* Fast - Returns hash type and plaintext. The second an API returns True for the found hash, it stops all API calls and returns it (so it's physically fast)
* Not-fast - Returns hash type and plaintext. Goes through every single API and returns the plaintext at the end, does not stop prematurely. This might be so the company can see if their API key is working for a server, or for people to test if their newly added API works :slight_smile: