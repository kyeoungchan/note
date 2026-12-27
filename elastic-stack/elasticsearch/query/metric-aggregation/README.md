# 🧑🏻‍💻 Metric Aggregation

---

> [!TIP]
> 파일명: simple_basketball.json
```json
{ "index" : { "_index" : "basketball", "_id" : "1" } }
{"team" : "Chicago Bulls","name" : "Michael Jordan", "points" : 30,"rebounds" : 3,"assists" : 4, "submit_date" : "1996-10-11"}
{ "index" : { "_index" : "basketball", "_id" : "2" } }
{"team" : "Chicago Bulls","name" : "Michael Jordan","points" : 20,"rebounds" : 5,"assists" : 8, "submit_date" : "1996-10-11"}
```

<br>

> [!TIP]
> 파일명: avg_points_aggs.json    
> points 필드의 평균값을 구한다.
```json
{
	"size" : 0,
	"aggs" : {
		"avg_score" : {
			"avg" : {
				"field" : "points"
			}
		}
	}
}
```
```shell
$ curl -k -u elastic -X GET "https://localhost:9200/basketball/_search?pretty" \
  -H "Content-Type: application/json" \
  --data-binary @avg_points_aggs.json
Enter host password for user 'elastic':
{
  "took" : 64,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 2,
      "relation" : "eq"
    },
    "max_score" : null,
    "hits" : [ ]
  },
  "aggregations" : {
    "avg_score" : {
      "value" : 25.0
    }
  }
}

```

<br>

> [!TIP]
> 파일명: max_points_aggs.json    
> points 필드의 최댓값을 구한다.
```json
{
	"size" : 0,
	"aggs" : {
		"max_score" : {
			"max" : {
				"field" : "points"
			}
		}
	}
}
```
```shell
$ curl -k -u elastic -XGET https://localhost:9200/basketball/_search?pretty \
> -H "Content-Type: application/json" \
> --data-binary @max_points_aggs.json
Enter host password for user 'elastic':
{
  "took" : 6,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 2,
      "relation" : "eq"
    },
    "max_score" : null,
    "hits" : [ ]
  },
  "aggregations" : {
    "max_score" : {
      "value" : 30.0
    }
  }
}
```

<br>

**출처**  
- [ELK 스택 (ElasticSearch, Logstash, Kibana) 으로 데이터 분석](https://biz.inflearn.com/course/elk-%EC%8A%A4%ED%83%9D-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%B6%84%EC%84%9D/dashboard?cid=37069)