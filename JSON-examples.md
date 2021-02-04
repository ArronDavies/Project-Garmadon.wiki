# To Master Server

### Register with the master server.

```json
{
  "type": 1,
  "ip": "127.0.0.1",
  "port": 1001,
  "playerCount": 3,
  "maxPlayerCount": 32,
  "players":["John", "Jeremy", "Sam Pound"],
  "keepAlive": 1612442147,
  "zone": 1200
}
```

### Keep Alive Message.

```json
{
  "type": 2,
  "keepAlive": 1612442147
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

