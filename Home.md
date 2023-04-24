How it works:

Alice downloads the program and runs it her laptop. Her browser opens up, and she signs up. A private and a public key are created for her.

In the web UI she can write posts. Posts have:

- Status: draft, scheduled, published
- Radius: 0 (private), 1 (friends), 2 (friends of friends), ..., infinity.

The data is stored locally. Each post has a UUID (1?) and is encrypted with a [HKDF](https://cryptography.io/en/latest/hazmat/primitives/key-derivation-functions/#hkdf) key derived from Alice's secret key using its UUID as the info.

Alice gives Bob her public key. Bob sends Alice a friend request (using the gossip protocol? or [aioice](https://github.com/jlaine/aioice)), and she accepts. Alice chooses an expiration date for Bob's token, say 1 week. She generates him a [macaroon](https://github.com/ecordell/pymacaroons) with 2 caveats:

```
id = bob_public_key
expire = +7 days
```

Since Alice and Bob are now friends, Bob's program asks for a copy of Alice's data, and vice-versa. Bob's program goes over all of Alice's posts and asks for a key to them by doing a request for each one:

```
GET /posts/post-uuid/
Auth: Bearer macaroon
```

For published posts that have a radius of 1+ Alice's program responds with the key to unencrypt the post. Other posts return a 403. Bob's program now shows Alice's posts in Bob's timeline. (Maybe we should use a different HTTP status for scheduled posts?, or use [Retry-After](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Retry-After)?)

If Alice's laptop dies or get stolen she can recover all her posts from Bob, even the ones that were private and Bob didn't have access.

Charlie is friends with Bob. He asks Bob for Alice's contents, and Bob generates Charlie a derived macaroon:

```
id = bob_public_key
expire = +7 days
id = charlib_public_key
expire = +1 month
```

Charlie can use this macaroon to request Alice the key to her posts, so they can show up in his timeline. Only posts with a radius of 2+ (friends of friends) will return a key. This allows Charlie to read Alice's posts even when Bob's offline or has left the network.

Each user has a profile, with an arbitrary number of tuples with `(key, value, radius)`. Eg, Alice might have:

- name, Alice Doe, 2
- email, alicedoe@example.org, 1

So only her friends can see her email, but their friends can see her name.