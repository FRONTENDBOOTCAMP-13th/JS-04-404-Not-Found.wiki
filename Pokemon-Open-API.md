#Pokémon TCG API
- 도감 번호에 맞는 카드 이미지 호출
```js
https://api.pokemontcg.io/v2/cards?q=nationalPokedexNumbers:${dogamNum}
```
- 레어카드 우선찾기 조건
```js
    const exCard = cardVersion.find(card =>
      card.rarity?.toLowerCase().includes('ex'),
    );
```

# Poké API
- 포켓몬 정보 호출

https://pokeapi.co/api/v2/pokemon/${pokeNum}