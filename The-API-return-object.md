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