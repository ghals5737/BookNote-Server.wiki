# Naver Open API를 이용한 책검색

`Naver Open API`를 사용하여 주어진 검색어(`query`)로 책 정보를 검색합니다.

Redis를 통해 캐시된 데이터를 우선 확인하고, 없을 경우 외부 API를 호출하여 데이터를 가져오는 로직으로 성능을 최적화

### 처리 과정

1. **Redis 캐시 확인**:

   ```
   String redisKey = "search:" + query;
   String cachedResult = redisRepository.getCache(redisKey);
   ```

   - `query` 값을 기반으로 Redis에서 해당 검색어에 대한 캐시 데이터를 가져오기 위해 Redis 키(`redisKey`)를 생성.
   - `redisRepository.getCache(redisKey)`를 사용해 Redis에서 이 키에 해당하는 캐시된 데이터를 조회.
   - 캐시된 데이터가 있으면 `cachedResult` 변수에 저장.

2. **캐시된 데이터 처리**:

   ```
   if (cachedResult != null) {
       try {
           JsonNode items = objectMapper.readTree(cachedResult);
           return objectMapper.readValue(items.toString(), new TypeReference<>() {});
       } catch (Exception e) {
           throw new RuntimeException("Error parsing cached response", e);
       }
   }
   ```

   - 캐시된 결과(`cachedResult`)가 있으면 이를 JSON으로 파싱
   - `objectMapper`를 사용하여 데이터를 `BookSearch` 객체 리스트로 역직렬화 한다

3. **외부 API 호출**

   - 캐시된 데이터가 없을 경우, 네이버 책 검색 API (`naverBookSearchApi.search(query)`)를 호출

4. **API 응답 처리 및 캐싱**:

   ```
   JsonNode root = objectMapper.readTree(result);
   JsonNode items = root.path("items");
   
   redisRepository.setCache(redisKey, items.toString(), 1, TimeUnit.HOURS);
   
   return objectMapper.readValue(items.toString(), new TypeReference<>() {});
   ```

   - API 호출 결과를 JSON으로 파싱하여 `Redis`에 캐시합니다. 캐시된 데이터는 1시간 동안 유지되도록 설정

