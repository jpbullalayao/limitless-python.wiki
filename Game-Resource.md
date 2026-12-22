All of the below documentation assumes that you have run the following in your python console first:

```python
import limitless
limitless.api_token = "..."
```

## [Get list of games](https://docs.limitlesstcg.com/developer/games.html#get-games)
```python
limitless.Game.list()
```

### Sample Response

```python
{
  "data": [
    {
      "id": "PTCG",
      "name": "Pokémon TCG",
      "metagame": true
    }
  ]
}
```

## [Get list of decks](https://docs.limitlesstcg.com/developer/games.html#get-games-id-decks)
```python
limitless.Game.get_decks(id="PTCG")
```

### Sample Response

```python
{
  "data": [
    {
      "identifier": "aegislash-par",
      "name": "Aegislash",
      "cards": [
        {
          "count": "3",
          "name": "Aegislash",
          "set": "PAR"
        }
      ]
    }
  ]
}
```
