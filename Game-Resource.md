All of the below documentation assumes that you have run the following in your python console first:

```python
import limitless
limitless.api_token = "..."
```

## [Get list of games](https://docs.limitlesstcg.com/developer/games.html#get-games)
```python
limitless.Game.list()
```

## [Get list of decks](https://docs.limitlesstcg.com/developer/games.html#get-games-id-decks)]
```python
limitless.Game.get_decks(id="PTCG")
```