# 💻 엘라스틱서치 기본
> Mac 환경과 Elasticsearch 9.1.2 버전으로 기록하였습니다.

- [✅ 데이터 CRUD](#-데이터-crud)
- [✅ 시스템 상태 확인](#-시스템-상태-확인)
- [✅ 벌크 데이터 파일로 실행하기](#-벌크-데이터-파일로-실행하기)
- [✅ 명시적 매핑](#-명시적-매핑)

<br>

## ✅ 데이터 CRUD

### 🚀 인덱스 CRUD

```shell
# classes라는 인덱스 조회, ?pretty 옵션을 통해 이쁘게 출력
$ curl -k -u elastic -XGET https://localhost:9200/classes

# classes라는 인덱스 생성
$ curl -k -u elastic -XPUT https://localhost:9200/classes
{"acknowledged":true,"shards_acknowledged":true,"index":"classes"}

# 생성된 인덱스 확인
$ curl -k -u elastic -XGET https://localhost:9200/classes?pretty
{
  "classes" : {
    "aliases" : { },
    "mappings" : { },
    "settings" : {
      "index" : {
        "routing" : {
          "allocation" : {
            "include" : {
              "_tier_preference" : "data_content"
            }
          }
        },
        "number_of_shards" : "1",
        "provided_name" : "classes",
        "creation_date" : "1796994326893",
        "number_of_replicas" : "1",
        "uuid" : "_mLQvgRnR6aT3wST_i-ybQ",
        "version" : {
          "created" : "9033000"
        }
      }
    }
  }
}

# 인덱스 지우기
$ curl -k -u elastic -XDELETE https://localhost:9200/classes
{"acknowledged":true}
```

<br>

### 🚀 Document CRUD

#### ✔️ Document 생성
```shell
# oneclass.json에 있는 document를 생성한다.
$ curl -k -u elastic -XPOST https://localhost:9200/classes/_doc/1 \
> -H 'Content-Type: application/json' \
> -d @oneclass.json
Enter host password for user 'elastic':
{"_index":"classes","_id":"1","_version":1,"result":"created","_shards":{"total":2,"successful":1,"failed":0},"_seq_no":0,"_primary_term":1}

# 생성된 document 조회하기
$ curl -k -u elastic -XGET https://localhost:9200/classes/_doc/1/?pretty
{
  "_index" : "classes",
  "_id" : "1",
  "_version" : 1,
  "_seq_no" : 0,
  "_primary_term" : 1,
  "found" : true,
  "_source" : {
    "title" : "Machine Learning",
    "Professor" : "Minsuk Heo",
    "major" : "Computer Science",
    "semester" : [
      "spring",
      "fall"
    ],
    "student_count" : 100,
    "unit" : 3,
    "rating" : 5
  }
}
```

> [!IMPORTANT]
> 만약 문서에서 /classes/class/1 형식을 쓰고 있다면 6.x 이전 기준 자료이다.  
> `_doc`으로 고정해야한다.  

<br>

#### ✔️ Document 업데이트
```shell
# 생성된 document 확인
$ curl -k -u elastic -XGET https://localhost:9200/classes/_doc/1/?pretty
Enter host password for user 'elastic':
{
  "_index" : "classes",
  "_id" : "1",
  "_version" : 1,
  "_seq_no" : 0,
  "_primary_term" : 1,
  "found" : true,
  "_source" : {
    "title" : "Machine Learning",
    "Professor" : "Minsuk Heo",
    "major" : "Computer Science",
    "semester" : [
      "spring",
      "fall"
    ],
    "student_count" : 100,
    "unit" : 3,
    "rating" : 5
  }
}

# Document 업데이트
curl -k -u elastic -XPOST "https://localhost:9200/classes/_update/1?pretty" \
  -H 'Content-Type: application/json' \
  -d '{"doc": {"unit": 1}}'
Enter host password for user 'elastic':
{
  "_index" : "classes",
  "_id" : "1",
  "_version" : 2,
  "result" : "updated",
  "_shards" : {
    "total" : 2,
    "successful" : 1,
    "failed" : 0
  },
  "_seq_no" : 1,
  "_primary_term" : 2
}

# 업데이트 결과
$ curl -k -u elastic -XGET https://localhost:9200/classes/_doc/1/?pretty
Enter host password for user 'elastic':
{
  "_index" : "classes",
  "_id" : "1",
  "_version" : 2,
  "_seq_no" : 1,
  "_primary_term" : 2,
  "found" : true,
  "_source" : {
    "title" : "Machine Learning",
    "Professor" : "Minsuk Heo",
    "major" : "Computer Science",
    "semester" : [
      "spring",
      "fall"
    ],
    "student_count" : 100,
    "unit" : 1, # 업데이트 확인
    "rating" : 5
  }
}
```

<br>

> [!NOTE]
> script를 통해 연산을 통해서도 업데이트를 할 수 있다.  
> 아래에 예시가 있다.

```shell
# +=5로 연산
$ curl -k -u elastic -XPOST https://localhost:9200/classes/_update/1 \
> -H 'Content-Type: application/json' \
> -d '{ "script": "ctx._source.unit+=5" }'
Enter host password for user 'elastic':
{"_index":"classes","_id":"1","_version":3,"result":"updated","_shards":{"total":2,"successful":1,"failed":0},"_seq_no":2,"_primary_term":2}

$ curl -k -u elastic -XGET https://localhost:9200/classes/_doc/1/?pretty
Enter host password for user 'elastic':
{
  "_index" : "classes",
  "_id" : "1",
  "_version" : 3,
  "_seq_no" : 2,
  "_primary_term" : 2,
  "found" : true,
  "_source" : {
    "title" : "Machine Learning",
    "Professor" : "Minsuk Heo",
    "major" : "Computer Science",
    "semester" : [
      "spring",
      "fall"
    ],
    "student_count" : 100,
    "unit" : 6, # +5가 됨
    "rating" : 5
  }
}

```

<br>

## ✅ 시스템 상태 확인
Kibana 콘솔 창에서 `GET _cat/indices?v` 를 입력하면 현재 클러스터에서의 인덱스들 상태를 확인할 수 있다.  
파라미터는 다음과 같다.
- v: 컬럼 헤더 확인
- s: 정렬
- h: 헤더

<br>

Terminal 창에서도 `curl` 명령어를 통해 호출할 수 있다.  
```shell
curl -kX GET "https://localhost:9200/_cat/indices?v" -u elastic:???
```

> [!WARNING]
> 하지만 위의 방법은 셀 히스토리에 비밀번호가 남으므로 주의해야 한다.  
> 대신 아래의 커맨드를 사용하는 것이 좋다.

```shell
curl -k -u elastic -XGET "https://localhost:9200/_cat/indices?v"
```

<br>

> 참고로 -k 옵션이 있어야 일시적으로 Mac의 curl 보안을 우회할 수 있다.  
> elasticsearch 8.0 버전부터는 기본적으로 SSL/TLS가 활성화되어 "https"로 통신해야한다.   
> 그리고 ???에는 elasticsearch의 따로 저장한 비밀번호를 입력한다.  
> → 안 그러면 `missing authentication credentials for REST request` 에러가 난다.  

<br>

## ✅ 벌크 데이터 파일로 실행하기
원하는 경로에서 파일을 생성한다.
```text
# example 디렉터리 생성 및 이동
mkdir example
cd example

# bulk_index2 파일 생성
touch bulk_index2
```

그리고 해당 파일에 bulk 데이터를 입력한다.
```text
# bulk_index2 파일 수정
vi bulk_index2
```
아래와 같은 내용이 `bulk_index2` 파일에 입력된다.
```text
{"index": {"_index": "index2", "_id": "6"}}
{"name": "hong", "age": 10, "gender": "female"}
{"index": {"_index": "index2", "_id": "7"}}
{"name": "choi", "age": 90, "gender": "male"}
```

<br>

그리고 example 디렉토리에서 아래와 같은 명령어를 입력한다.

```text
curl -kH "Content-Type: application/x-ndjson" -XPOST https://localhost:9200/_bulk --data-binary @./bulk_index2 -u elastic:???
```

<br>

> 참고로 -k 옵션이 있어야 일시적으로 Mac의 curl 보안을 우회할 수 있다.  
> elasticsearch 8.0 버전부터는 기본적으로 SSL/TLS가 활성화되어 "https"로 통신해야한다.  
> 그리고 ???에는 elasticsearch의 따로 저장한 비밀번호를 입력한다.  
> → 안 그러면 `missing authentication credentials for REST request` 에러가 난다.

<br>

그러면 다음과 같은 결과가 나온다.

```text
{"errors":false,"took":0,"items":[{"index":{"_index":"index2","_id":"6","_version":1,"result":"created","_shards":{"total":2,"successful":1,"failed":0},"_seq_no":7,"_primary_term":2,"status":201}},{"index":{"_index":"index2","_id":"7","_version":1,"result":"created","_shards":{"total":2,"successful":1,"failed":0},"_seq_no":8,"_primary_term":2,"status":201}}]}
```

<br>

그리고 Kibana에서 `GET index2/_search` 명령어를 통해 확인해보면 데이터가 추가로 인덱싱된 것을 확인할 수 있다.

<br>

> [!NOTE]
> 두 번째 실습이다.  
> 여기서는 패스워드가 스크립트 히스토리에 안 남기는 버전으로 커맨드를 작성하였다.

```shell
# classes.json에 적힌 json 파일을 읽어 document들 생성
$ curl -k -u elastic -XPOST https://localhost:9200/_bulk?pretty --data-binary @classes.json \
> -H 'Content-Type: application/json'
Enter host password for user 'elastic':
{
  "errors" : false,
  "took" : 0,
  "items" : [
    {
      "index" : {
        "_index" : "classes",
        "_id" : "1",
        "_version" : 4,
        "result" : "updated",
        "_shards" : {
          "total" : 2,
          "successful" : 1,
          "failed" : 0
        },
        "_seq_no" : 3,
        "_primary_term" : 2,
        "status" : 200
      }
    },
    {
      "index" : {
        "_index" : "classes",
        "_id" : "2",
        "_version" : 1,
        "result" : "created",
        "_shards" : {
          "total" : 2,
          "successful" : 1,
          "failed" : 0
        },
        "_seq_no" : 4,
        "_primary_term" : 2,
        "status" : 201
      }
    }
  ]
}

# 하나만 조회
$ curl -k -u elastic -XGET https://localhost:9200/classes/_doc/2/?pretty
Enter host password for user 'elastic':
{
  "_index" : "classes",
  "_id" : "2",
  "_version" : 1,
  "_seq_no" : 4,
  "_primary_term" : 2,
  "found" : true,
  "_source" : {
    "title" : "Network",
    "Professor" : "Minsuk Heo",
    "major" : "Computer Science",
    "semester" : [
      "fall"
    ],
    "student_count" : 50,
    "unit" : 3,
    "rating" : 4
  }
}
```

<br>

## ✅ 명시적 매핑
직접 매핑을 지정하여 인덱스 생성
```shell
# index3를 만들면서 직접 매핑
PUT index3
{
    "mappings": {
        "properties": {
            "age": {"type": "short"},
            "name": {"type": "text"},
            "gender": {"type": "keyword"}
        }
    }
}
```

<br>

```shell
# index3 인덱스 매핑 결과
GET index3/_mapping
```
```shell
{
  "index3": {
    "mappings": {
      "properties": {
        "age": {
          "type": "short"
        },
        "gender": {
          "type": "keyword"
        },
        "name": {
          "type": "text"
        }
      }
    }
  }
}
```

<br>

```shell
# 타입을 맞지 않게 도큐먼트 생성 시도 시
PUT index3/_doc/1
{
    "age": "20 years old",
    "country": "korea"
}
```
```shell
{
  "error": {
    "root_cause": [
      {
        "type": "document_parsing_exception",
        "reason": "[1:13] failed to parse field [age] of type [short] in document with id '1'. Preview of field's value: '20 years old'"
      }
    ],
    "type": "document_parsing_exception",
    "reason": "[1:13] failed to parse field [age] of type [short] in document with id '1'. Preview of field's value: '20 years old'",
    "caused_by": {
      "type": "number_format_exception",
      "reason": "For input string: \"20 years old\""
    }
  },
  "status": 400
}
```

<br>

```shell
# 새로운 필드는 그냥 추가가 된다.
PUT index3/_doc/1
{
    "country": "korea"
}
```
```shell
{
  "_index": "index3",
  "_id": "1",
  "_version": 1,
  "result": "created",
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 0,
  "_primary_term": 1
}
```

<br>

```shell
GET index3/_mapping
```
```shell
{
  "index3": {
    "mappings": {
      "properties": {
        "age": {
          "type": "short"
        },
        "country": {
          "type": "text",
          "fields": {
            "keyword": {
              "type": "keyword",
              "ignore_above": 256
            }
          }
        },
        "gender": {
          "type": "keyword"
        },
        "name": {
          "type": "text"
        }
      }
    }
  }
}
```

<br>

### ✔️ 두 번째 실습

파일명: `classRating_mapping.json`
```json
{
  "properties": {
    "title": {"type": "text"}, 
    "professor": {"type": "keyword"}, 
    "major": {"type": "keyword"}, 
    "semester": {"type": "keyword"}, 
    "student_count": {"type": "integer"}, 
    "unit": {"type": "integer"}, 
    "rating": {"type": "integer"}, 
    "submit_date": {"type": "date", "format": "yyyy-MM-dd"}, 
    "school_location": {"type": "geo_point"}
  }
}
```

````shell
# 기존에 이미 있던 classes 인덱스 삭제
$ curl -k -u elastic -XDELETE https://localhost:9200/classes

# 단순 PUT
$ curl -k -u elastic -XPUT https://localhost:9200/classes

# 인덱스 생성 결과 확인. mappings는 비어있다.
$ curl -k -u elastic -XGET https://localhost:9200/classes?pretty
Enter host password for user 'elastic':
{
  "classes" : {
    "aliases" : { },
    "mappings" : { },
    "settings" : {
      "index" : {
        "routing" : {
          "allocation" : {
            "include" : {
              "_tier_preference" : "data_content"
            }
          }
        },
        "number_of_shards" : "1",
        "provided_name" : "classes",
        "creation_date" : "1797804966309",
        "number_of_replicas" : "1",
        "uuid" : "buYXO9FQQxKBiBEmbABc4w",
        "version" : {
          "created" : "9033000"
        }
      }
    }
  }
}

# 파일을 읽어서 매핑 생성
$ curl -k -u elastic -XPUT https://localhost:9200/classes/_mapping -d @classRating_mapping.json -H "Content-Type: application/json"
Enter host password for user 'elastic':
{"acknowledged":true}

# 매핑 생성 확인
$ curl -k -u elastic -XGET https://localhost:9200/classes?pretty
Enter host password for user 'elastic':
{
  "classes" : {
    "aliases" : { },
    "mappings" : {
      "properties" : {
        "major" : {
          "type" : "keyword"
        },
        "professor" : {
          "type" : "keyword"
        },
        "rating" : {
          "type" : "integer"
        },
        "school_location" : {
          "type" : "geo_point"
        },
        "semester" : {
          "type" : "keyword"
        },
        "student_count" : {
          "type" : "integer"
        },
        "submit_date" : {
          "type" : "date",
          "format" : "yyyy-MM-dd"
        },
        "title" : {
          "type" : "text"
        },
        "unit" : {
          "type" : "integer"
        }
      }
    },
    "settings" : {
      "index" : {
        "routing" : {
          "allocation" : {
            "include" : {
              "_tier_preference" : "data_content"
            }
          }
        },
        "number_of_shards" : "1",
        "provided_name" : "classes",
        "creation_date" : "1797804966309",
        "number_of_replicas" : "1",
        "uuid" : "buYXO9FQQxKBiBEmbABc4w",
        "version" : {
          "created" : "9033000"
        }
      }
    }
  }
}

# 여러 개의 도큐먼트 벌크 생성
$ curl -k -u elastic -XPOST https://localhost:9200/_bulk?pretty --data-binary @classes.json \
> -H 'Content-Type: application/json'
Enter host password for user 'elastic':
{
  "errors" : false,
  "took" : 0,
  "items" : [
    {
      "index" : {
        "_index" : "classes",
        "_id" : "1",
        "_version" : 1,
        "result" : "created",
        "_shards" : {
          "total" : 2,
          "successful" : 1,
          "failed" : 0
        },
        "_seq_no" : 0,
        "_primary_term" : 2,
        "status" : 201
      }
    },
    {
      "index" : {
        "_index" : "classes",
        "_id" : "2",
        "_version" : 1,
        "result" : "created",
        "_shards" : {
          "total" : 2,
          "successful" : 1,
          "failed" : 0
        },
        "_seq_no" : 1,
        "_primary_term" : 2,
        "status" : 201
      }
    }
  ]
}

# 도큐먼트 생성 확인
$ curl -k -u elastic https://localhost:9200/classes/_doc/1?pretty
Enter host password for user 'elastic':
{
  "_index" : "classes",
  "_id" : "1",
  "_version" : 1,
  "_seq_no" : 0,
  "_primary_term" : 2,
  "found" : true,
  "_source" : {
    "title" : "Machine Learning",
    "Professor" : "Minsuk Heo",
    "major" : "Computer Science",
    "semester" : [
      "spring",
      "fall"
    ],
    "student_count" : 100,
    "unit" : 3,
    "rating" : 5
  }
}
````


<br>

**참고 자료**  
- [엘라스틱 스택 개발부터 운영까지](https://product.kyobobook.co.kr/detail/S000001932755)
- [ELK 스택 (ElasticSearch, Logstash, Kibana) 으로 데이터 분석](https://biz.inflearn.com/course/elk-%EC%8A%A4%ED%83%9D-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%B6%84%EC%84%9D/dashboard?cid=37069)