All of the below documentation assumes that you have run the following in your python console first:

```python
import limitless
limitless.api_token = "..."
```

## [Get list of tournaments](https://docs.limitlesstcg.com/developer/tournaments.html#get-tournaments)
```python
limitless.Tournament.list()
```

The `list()` function also supports the same parameters that are supported by the Limitless `GET /tournaments` endpoint:

```python
# Using game param
limitless.Tournament.list(game="VGC")

# Using format param
limitless.Tournament.list(format="VGC23")

# Using limit param
limitless.Tournament.list(limit=100)
```

## [Get tournament details](https://docs.limitlesstcg.com/developer/tournaments.html#get-tournaments-id-details)
```python
limitless.Tournament.get_details(id="64a347f1fa3294423e4e0d23")
```

## [Get tournament standings](https://docs.limitlesstcg.com/developer/tournaments.html#get-tournaments-id-standings)
```python
limitless.Tournament.get_standings(id="64a347f1fa3294423e4e0d23")
```

## [Get tournament pairings](https://docs.limitlesstcg.com/developer/tournaments.html#get-tournaments-id-pairings)
```python
limitless.Tournament.get_pairings(id="64a347f1fa3294423e4e0d23")
```