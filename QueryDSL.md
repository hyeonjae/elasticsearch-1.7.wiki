# QueryDSL

elasticsearch 에서 제공하는 JSON 형태로 정의한 질의어이다.
검색 질의는 크게 두가지로 할 수 있다. Query와 Filter이다. 
Query는 검색시 스코어값을 계산하고, Filter는 Yes/No 형태로만 결과를 가져온다.
Query는 캐싱하지 않고, Filter는 캐싱한다.
이런저런 이유로 Filter가 속도는 빠르다. 상황에 맞게 사용하면 된다.

### Queries
풀 텍스트 검색을 하는경우, 혹은 스코어값이 필요한 경우 Filter 대신 Query를 사용하면 된다.

- [Match Query](https://github.com/hyeonjae/elasticsearch-1.7/wiki/QueryDSL#match-query)
- [Multi Match Query](https://github.com/hyeonjae/elasticsearch-1.7/wiki/QueryDSL#multi-match-query)
- [Bool Query](https://github.com/hyeonjae/elasticsearch-1.7/wiki/QueryDSL#bool-query)
- Boosting Query
- Common Terms Query
- Constant Score Query
- Dis Max Query
- Filtered Query
- Fuzzy Like This Query
- Fuzzy Like This Field Query
- Function Score Query
- Fuzzy Query
- GeoShape Query
- Has Child Query
- Has Parent Query
- Ids Query
- Indices Query
- Match All Query
- More Like This Query
- Nested Query
- Prefix Query
- Query String Query
- Simple Query String Query
- Range Query
- Regexp Query
- Span First Query
- Span Multi Term Query
- Span Near Query
- Span Not Query
- Span Or Query
- Span Term Query
- Term Query
- Terms Query
- Top Children Query
- Wildcard Query
- Minimum Should Match
- Multi Term Query Rewrite
- Template Query

### Filters

- And Filter
- Bool Filter
- Exists Filter
- Geo Bounding Box Filter
- Geo Distance Filter
- Geo Distance Range Filter
- Geo Polygon Filter
- GeoShape Filter
- Geohash Cell Filter
- Has Child Filter
- Has Parent Filter
- Ids Filter
- Indices Filter
- Limit Filter
- Match All Filter
- Missing Filter
- Nested Filter
- Not Filter
- Or Filter
- Prefix Filter
- Query Filter
- Range Filter
- Regexp Filter
- Script Filter
- Term Filter
- Terms Filter
- Type Filter

---

##### Match Query
기본적으로 아래와 같이 사용한다.
```json
{
    "match" : {
        "message" : "this is a test"
    }
}
```

`operator` 필드를 추가할 수 있는데, `boolean` 연산을 지정할 수 있다. 기본값으로 `or`가 지정되어 있다. `and`, `or`, `should`를 지정할 수 있고, `should`의 경우 `minimum_should_match`로 '최소 should가 몇개 이상 일치'를 지정할 수 있다.
```json
{
    "match" : {
        "message" : {
            "query" : "this is a test",
            "operator" : "and"
        }
    }
}
```

analyzer가 모든 토큰을 제거해서 결과적으로 빈 쿼리 된 경우, `zero_terms_query`로 해당 케이스에 대한 동작을 정의할 수 있다.
기본값은 `none`이고, `all`로 지정하면 `match_all` query와 같은 동작을 한다.
```json
{
    "match" : {
        "message" : {
            "query" : "to be or not to be",
            "operator" : "and",
            "zero_terms_query": "all"
        }
    }
}
```

Query String Query과의 차이는, Match는 쿼리를 파싱 하지 않는다. 즉, 와일드 카드나 다른 고급 기능을 사용하지 않는다.

##### Multi Match Query
Match Query와 같지만, 검색할 필드를 여러개 지정할 수 있다. 다음은 "subject" 필드와 "message" 필드에서 "this is a test"라는 문자열을 검색하는 쿼리이다.
```json
{
  "multi_match" : {
    "query": "this is a test", 
    "fields": [ "subject", "message" ] 
  }
}
```

다음과 같이 검색할 필드에 와일드 카드로 지정할 수 있다.
```json
{
  "multi_match" : {
    "query": "Will Smith",
    "fields": [ "title", "*_name" ] 
  }
}
```

caret(`^`)으로 필드마다 각각 가중치(boost)를 부여할 수 있다. 다음은 "subject" 필드와 "message" 필드에서 "this is a test" 문자열을 검색하는데, "subject"에서 검색된 결과의 스코어에 가중치 3을 부여한다.
```json
{
  "multi_match" : {
    "query" : "this is a test",
    "fields" : [ "subject^3", "message" ] 
  }
}
```

type을 지정할 수 있는데, 종류는 다음과 같다.
 - best_fields (default)
 - most_fields
 - cross_fields
 - phrase
 - phrase_prefix

```json
{
  "multi_match" : {
    "query":      "Will Smith",
    "type":       "best_fields",
    "fields":     [ "first_name", "last_name" ],
    "operator":   "and" 
  }
}
```
위처럼 검색할 경우 'best_fields'는 다음과 같이 동작한다.
"first_name" 필드에서 'Will'이 있으면서, 'Smith'가 있는 document를 찾는다.
그리고 "last_name" 필드에서도 'Will'이 있으면서, 'Smith'가 있는 document를 찾는다.
하지만 의도는 그게 아니다.
"first_name" 필드에서 'Will'이 있으면서, "last_name" 필드에 'Smith'가 있거나
"last_name" 필드에서 'Will'이 있으면서, "last_name" 필드에 'Smith'가 있는 document를 찾고 싶은 경우
'best_fields' 대신 'cross_fields'를 사용한다.

##### Bool Query

여러 쿼리들을 조합한다.
 - must: 반드시 매칭되어야 한다.
 - should: `minimum_should_match`에 영향을 주는 옵션이다.
 - must_not: 반드시 매칭되지 않아야 한다.

사용법은 아래와 같다.
```json
{
    "bool" : {
        "must" : {
            "term" : { "user" : "kimchy" }
        },
        "must_not" : {
            "range" : {
                "age" : { "from" : 10, "to" : 20 }
            }
        },
        "should" : [
            {
                "term" : { "tag" : "wow" }
            },
            {
                "term" : { "tag" : "elasticsearch" }
            }
        ],
        "minimum_should_match" : 1,
        "boost" : 1.0
    }
}
```
"minimum_should_match"가 1이므로, "should"에서 최소 1개이상 매칭이 되어야 한다.


##### Boosting Query
##### Common Terms Query
##### Constant Score Query
##### Dis Max Query
##### Filtered Query
##### Fuzzy Like This Query
##### Fuzzy Like This Field Query
##### Function Score Query
##### Fuzzy Query
##### GeoShape Query
##### Has Child Query
##### Has Parent Query
##### Ids Query
##### Indices Query
##### Match All Query
##### More Like This Query
##### Nested Query
##### Prefix Query
##### Query String Query
##### Simple Query String Query
##### Range Query
##### Regexp Query
##### Span First Query
##### Span Multi Term Query
##### Span Near Query
##### Span Not Query
##### Span Or Query
##### Span Term Query
##### Term Query
##### Terms Query
##### Top Children Query
##### Wildcard Query
##### Minimum Should Match
##### Multi Term Query Rewrite
##### Template Query