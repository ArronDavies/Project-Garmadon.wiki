# To Master Server

### Register with the master server.

```json
{
  "type": 1,
  "ip": "127.0.0.1",
  "port": 1001,
  "playerCount": 3,
  "players":["John", "Jeremy", "Sam Pound"],
  "KeepAlive": 1612442147
}
```

### Keep Alive Message.

```json
{
  "type": 2,
  "KeepAlive": 1612442147
}
```

### Update Players.

```json
{
  "type": 3,
  "playerCount": 0,
  "players":["John", "Jeremy", "Sam Pound"],
}
```

### Shut down.

```json
{
  "type": 4
}
```

