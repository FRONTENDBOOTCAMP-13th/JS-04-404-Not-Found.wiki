# Pokémon TCG API
- 사용 api 주소
```
https://pokemontcg.io/
```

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
- 사용 api 주소
```
https://pokeapi.co/
```

- 포켓몬 정보 호출
```js
https://pokeapi.co/api/v2/pokemon/${pokeNum}
```

- 포켓몬 이미지(움짤호출)
```js
https://pokeapi.co/api/v2/pokemon-species/${pokeNum}
```
- 타입 한글명 가져오기
```js
const getKoreanTypeNames = async (typeUrls: string[]): Promise<string[]> => {
  const names = await Promise.all(
    typeUrls.map(async url => {
      const res = await fetch(url);
      const data = await res.json();
      const korean = data.names.find(
        (n: { language: { name: string }; name: string }) =>
          n.language.name === 'ko',
      );
      return korean?.name || data.name;
    }),
  );
  return names;
};
```