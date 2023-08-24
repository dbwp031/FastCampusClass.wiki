### 위치 
[문제 위치](https://github.com/dbwp031/FastCampusClass/blob/50e2047ae53c2fcf9eb25495676e6c73a475af54/Part02/boardProject/src/test/java/com/example/boardproject/service/HashtagServiceTest.java#L97)  
[0b44e09](https://github.com/dbwp031/FastCampusClass/commit/0b44e09f01dc1533f321b3b77434b3339a1bc4a2)  
# 상황
Mock을 사용하여 `findByHashtagNameIn` 함수 사용 시 2개의 객체가 반환될 수 있도록 하였는데, 하나의 객체만 반환되는 이슈 발생.
```java
    @DisplayName("해시태그 이름들을 입력하면, 저장된 해시태그 중에 매칭하는 것들을 중복 없이 반환한다.")
    @Test
    void givenHashtagNames_whenFindingHashtags_thenReturnsHashtagSet() {
        // Given
        Set<String> hashtagNames = Set.of("java", "spring", "boots");
        given(hashtagRepository.findByHashtagNameIn(hashtagNames)).willReturn(List.of(
                Hashtag.of("java"),
                Hashtag.of("spring")
        ));
        // When
        Set<Hashtag> hashtags = sut.findHashtagByNames(hashtagNames);
        // Then
        assertThat(hashtags).hasSize(2);
        then(hashtagRepository).should().findByHashtagNameIn(hashtagNames);
    }
```
# 원인
Hashtag 도메인에서 `equals`함수 처리에서 null일 경우에 false를 return 하도록 하지 않음.
따라서 둘 다 id가 null일 경우 true를 return 함.

함수 `findHashtagByNames`에서 List 객체를 HashSet으로 변경하는 과정에서 두 객체가 equal하다고 오판되어 객체 하나가 제거되는 이슈였음.

# 해결 과정
`equals` 함수에서  id가 null일 시 false를 return 하도록 함. 