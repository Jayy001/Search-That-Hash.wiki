The API returns this:

```
{"8743b52063cd84097a65d1633f5c74f5": {"hash_type": "md5", "plaintext": "password"}}
```

The key of the JSON object is the hash itself. If the hash did not crack it will return:

```
{"8743b52063cd84097a65d1633f5c74f5": "None"}
```

Otherwise it will return a dictionary containing the hash_type and the plaintext