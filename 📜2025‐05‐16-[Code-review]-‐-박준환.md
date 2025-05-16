# 🐾 Pokédex 프로젝트 코드 리뷰 상세 설명서

---

## 🕹 pokedex.ts 코드 리뷰

### 1. 코드 개요
포켓몬 도감(Pokédex)을 구현한 모듈로, 1세대 포켓몬 151마리를 API에서 불러와 카드 형태로 렌더링합니다. 모달 인터랙션, 비동기 데이터 로딩, 동적 DOM 조작을 포함한 종합적인 웹 컴포넌트입니다.

### 2. 주요 변수 및 요소 설명
```typescript
const pokeball = document.querySelector('.pokeball');
const typeModal = document.getElementById('type-modal');
const closeTypeModal = document.getElementById('close-type-modal');
const pokedex = document.getElementById('pokedex');
```
- `pokeball`: 모달 오픈 트리거 버튼
- `typeModal`: 포켓몬 타입 모달
- `closeTypeModal`: 모달 닫기 버튼
- `pokedex`: 포켓몬 카드 리스트 렌더링 영역

### 3. 핵심 함수 설명

#### 3.1 포켓몬 1마리 데이터를 불러오는 함수
```typescript
const fetchPokemon = async (id: number): Promise<Pokemon> => {
  const [pokemonRes, speciesRes] = await Promise.all([
    fetch(`https://pokeapi.co/api/v2/pokemon/${id}`).then(res => res.json()),
    fetch(`https://pokeapi.co/api/v2/pokemon-species/${id}`).then(res =>
      res.json(),
    ),
  ]);
  type NameEntry = {
    language: {
      name: string;
    };
    name: string;
  };

  const nameKor =
    speciesRes.names.find((n: NameEntry) => n.language.name === 'ko')?.name ||
    pokemonRes.name;

  const imgUrl = pokemonRes.sprites.front_default;
  const number = String(id).padStart(3, '0');
  return { name: nameKor, imgUrl, number };
};
```
- pokemon API와 species API를 동시에 fetch (Promise.all)
- 한글 이름이 존재하면 우선 사용, 없으면 영문 fallback
- 포켓몬 이미지 URL, 번호 포맷(#001) 형태로 가공
- 최종적으로 name, imgUrl, number를 포함한 Pokemon 객체 반환

#### 3.2 포켓몬 카드를 렌더링하는 함수
```typescript
const renderPokemonCard = (pokemon: Pokemon) => {
  const card = document.createElement('div');
  card.className = 'pokemon-card';
  card.innerHTML = `
    <img src="${pokemon.imgUrl}" alt="${pokemon.name}" />
    <div class="poke-num">#${pokemon.number}</div>
    <div class="poke-name">${pokemon.name}</div>
  `;
  pokedex?.appendChild(card);
};
```
- 포켓몬 정보를 기반으로 `.pokemon-card` DOM 요소 생성
- 카드 내부에 이미지, 포켓몬 번호, 이름 삽입
- 완성된 카드를 pokedex 컨테이너에 추가

#### 3.3 전체 포켓몬을 불러오는 함수
```typescript
const fetchAllPokemon = async () => {
  if (!pokedex) return;
  pokedex.innerHTML = '';
  for (let i = 1; i <= 151; i++) {
    const pokemon = await fetchPokemon(i);
    renderPokemonCard(pokemon);
  }
};
```
- pokedex 영역 초기화
- 1 ~ 151번까지 포켓몬 데이터를 순차적으로 불러옴
- fetchPokemon → renderPokemonCard 순으로 처리
- 동기적 반복이지만, 작은 데이터 규모에 적합한 방식

### 4. 이벤트 리스너 설명
```typescript
pokeball?.addEventListener('click', () => {
  typeModal?.classList.remove('hidden');
});

closeTypeModal?.addEventListener('click', () => {
  typeModal?.classList.add('hidden');
});

typeModal?.addEventListener('click', e => {
  if (e.target === typeModal) {
    typeModal.classList.add('hidden');
  }
});
```
- pokeball 클릭 → 모달 open
- closeTypeModal 클릭 → 모달 close
- 모달 외부 클릭 시 모달 close (target 검증)

### 5. 기타 동작 및 효과 설명
- 포켓몬 번호를 3자리 문자열 포맷으로 정리 (`padStart`)
- 모달 인터랙션 시 UX 고려 (오버레이 외부 클릭 대응)
- fetch 최적화 (species와 pokemon 데이터를 병렬 fetch)

### 6. 코드의 주요 특징 및 패턴
- 병렬 API 호출 (성능 최적화)
- 컴포넌트 방식 카드 렌더링 (createElement + innerHTML)
- 직관적인 DOM 이벤트 처리 (모달 제어 포함)
- 데이터 일관성 유지 (#001 ~ #151 번호 포맷)

### 7. 결론
데이터 로딩, 렌더링, 사용자 인터랙션을 모두 포괄하는 깔끔한 Pokédex 구현체. 코드가 명확하며, 실제 사용자를 고려한 UX 설계가 잘 녹아있다. 비동기 fetch와 DOM 조작의 교과서 같은 예시.

---