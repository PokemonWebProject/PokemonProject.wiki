## 뽑기 기능의 핵심코드 
1. PokemonInfoService
```java
public Optional<PokemonDetail> getRandom() {
    PokemonDetail data = mapper.getRandom();
    convertRawData(data);
    return Optional.ofNullable(data);
}
```
 ```text
 1) getRandom()메서드를 통해 랜덤 포켓몬 데이터를 포켓몬 DB에서 가져옵니다
 2) 가져온 데이터를 Raw형태로 변환 시켜서 Optinal형태로 pokemonDetail객체를 감싸 반환
 ```

2. PokemonMapper
```java
public interface PokemonMapper {
    PokemonDetail getRandom();
}
```
```xml
 <!-- 포켓몬 랜덤 조회 -->
    <select id="getRandom" resultMap="pokemonMap">
        <![CDATA[
        SELECT * FROM (SELECT ROWNUM NUM, P.* FROM POKEMON P ORDER BY DBMS_RANDOM.VALUE(0, 2000)) WHERE ROWNUM = 1
        ]]>
    </select>
```
```text
 1) PokemonMapper interface getRandom 메소드가 pokemonmapper.xml에 작성한 getRandom 쿼리 실행
```
3. ApiController
```java
@GetMapping("/random")
public PokemonDetail random() {
    PokemonDetail data = infoService.getRandom().orElseThrow(PokemonNotFoundException::new);
    return data;
}
```
```text
 1) random() 메소드가 포켓몬을 가져오기 위해 infoService.getRandom() 메소드를 호출 
 2) 만약 포켓몬이 보이지 않는다면 예외 처리(PokemonNotFoundException) 설정
 3) 정상 작동 시 PokemonDetail 객체로 반환
```

## 작동 순서
1. request 요청이 들어오면 DispatcherServlet가 apiController 클래스의 `random()`메서드로 라우팅
2. APiController의 `random()`메서드가 PokemonInfoService의 `getRandom()` 메서드 호출
3. PokemonInfoService의 `getRandom()` 메서드가 PokemonMapper의 `getRandom()` 메서드를 호출
4. PokemonMapper는 `SELECT * FROM (SELECT ROWNUM NUM, P.* FROM POKEMON P ORDER BY DBMS_RANDOM.VALUE(0, 2000)) WHERE ROWNUM = 1` SQL 쿼리를 실행하여 데이터베이스에서 랜덤 포켓몬을 가져옵니다.
5. PokemonInfoService의 `convertRawData(data)` 메서드가 raw 데이터를 Pokemon 객체로 변환하고 이를 PokemonDetail 객체에 setup
6. ApiController의 `random()` 메서드가 PokemonDetail 객체를 반환