Driplimit is configured


## Keys

### `POST /v1/keys.create` - Create a key
<details>
<summary> cURL example </summary>

```bash
$ curl -H "Content-Type: application/json" \
       -H "Authorization: Bearer <token>" \
       --data '
        {
          "ksid": "ks_abc",
          "expires_in": 300000,
          "expires_at": "0001-01-01T00:00:00Z",
          "ratelimit": {
            "limit": 5,
            "refill_rate": 1,
            "refill_interval": 1000
          }
        }' https://demo.driplim.it/v1/keys.create
```

```json
// 200 OK
{
  "kid": "k_xyz",
  "ksid": "ks_abc",
  "token": "demo_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "created_at": "2024-06-11T10:57:18.16029505+02:00",
  "ratelimit": {
    "state": {
      "remaining": 5,
      "last_refilled": "2024-06-11T10:57:18.160295329+02:00"
    },
    "limit": 5,
    "refill_rate": 1,
    "refill_interval": 1000
  },
  "expires_at": "2024-06-11T11:02:18.160295099+02:00"
}
```
</details>

#### Headers

* `Content-Type: application/json` - indicates the service to use json api
* `Authorization: Bearer <token>`  - the service key token

#### Parameters


* `ksid` - string  (required)


* `expires_in` - integer (in milliseconds) 


* `expires_at` - timestamp 


* `ratelimit` - object 


  * `limit` - integer 

  * `refill_rate` - integer 

  * `refill_interval` - integer (in milliseconds) 




### `POST /v1/keys.check` - Check a key
<details>
<summary> cURL example </summary>

```bash
$ curl -H "Content-Type: application/json" \
       -H "Authorization: Bearer <token>" \
       --data '
        {
          "ksid": "ks_abc",
          "token": "demo_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
        }' https://demo.driplim.it/v1/keys.check
```

```json
// 200 OK
{
  "kid": "k_xyz",
  "ksid": "ks_abc",
  "created_at": "2024-06-11T10:57:18.160298028+02:00",
  "ratelimit": {
    "state": {
      "remaining": 4,
      "last_refilled": "2024-06-11T10:57:18.160298138+02:00"
    },
    "limit": 5,
    "refill_rate": 1,
    "refill_interval": 1000
  },
  "expires_at": "2024-06-11T11:02:18.160298065+02:00"
}
```
</details>

#### Headers

* `Content-Type: application/json` - indicates the service to use json api
* `Authorization: Bearer <token>`  - the service key token

#### Parameters


* `ksid` - string  (required)


* `token` - string  (required)



### `POST /v1/keys.list` - List keys
<details>
<summary> cURL example </summary>

```bash
$ curl -H "Content-Type: application/json" \
       -H "Authorization: Bearer <token>" \
       --data '
        {
          "list": {
            "page": 1,
            "limit": 10
          },
          "ksid": "ks_abc"
        }' https://demo.driplim.it/v1/keys.list
```

```json
// 200 OK
{
  "list": {
    "page": 1,
    "limit": 10,
    "last_page": 1
  },
  "keys": [
    {
      "kid": "k_xyz",
      "ksid": "ks_abc",
      "created_at": "2024-06-11T10:57:18.160299382+02:00",
      "ratelimit": {
        "state": {
          "remaining": 4,
          "last_refilled": "2024-06-11T10:57:18.160299476+02:00"
        },
        "limit": 5,
        "refill_rate": 1,
        "refill_interval": 1000
      },
      "expires_at": "2024-06-11T11:02:18.160299428+02:00"
    }
  ]
}
```
</details>

#### Headers

* `Content-Type: application/json` - indicates the service to use json api
* `Authorization: Bearer <token>`  - the service key token

#### Parameters


* `list` - object 


  * `page` - integer 

  * `limit` - integer 



* `ksid` - string  (required)



### `POST /v1/keys.get` - Get a key
<details>
<summary> cURL example </summary>

```bash
$ curl -H "Content-Type: application/json" \
       -H "Authorization: Bearer <token>" \
       --data '
        {
          "ksid": "ks_abc",
          "kid": "k_xyz",
          "token": ""
        }' https://demo.driplim.it/v1/keys.get
```

```json
// 200 OK
{
  "kid": "k_xyz",
  "ksid": "ks_abc",
  "created_at": "2024-06-11T10:57:18.160300592+02:00",
  "ratelimit": {
    "state": {
      "remaining": 4,
      "last_refilled": "2024-06-11T10:57:18.160300759+02:00"
    },
    "limit": 5,
    "refill_rate": 1,
    "refill_interval": 1000
  },
  "expires_at": "2024-06-11T11:02:18.16030071+02:00"
}
```
</details>

#### Headers

* `Content-Type: application/json` - indicates the service to use json api
* `Authorization: Bearer <token>`  - the service key token

#### Parameters


* `ksid` - string The id of the keyspace to which the key belongs to (required)


* `kid` - string The id of the key to get (kid takes precedence over token if both are provided)


* `token` - string The token of the key to get



