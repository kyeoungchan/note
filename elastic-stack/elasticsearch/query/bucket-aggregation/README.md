# 🧑🏻‍💻 Bucket Aggregation
```shell
$ vi basketball_mapping.json
```
```json
{
  "properties": {
    "team":        { "type": "keyword" },
    "name":        { "type": "keyword" },
    "points":      { "type": "long" },
    "rebounds":    { "type": "long" },
    "assists":     { "type": "long" },
    "blocks":      { "type": "long" },
    "submit_date": { "type": "date", "format": "yyyy-MM-dd" }
  }
}
```
```shell
$ es -XDELETE https://localhost:9200/basketball
{"acknowledged":true}

$ es -XPUT https://localhost:9200/basketball
{"acknowledged":true,"shards_acknowledged":true,"index":"basketball"}

$ es -XPUT https://localhost:9200/basketball/_mapping -d @basketball_mapping.json
{"acknowledged":true}
```

<br>

```shell
vi twoteam_basketball.json
```
```json
{ "index" : { "_index" : "basketball", "_id" : "1" } }
{"team" : "Chicago","name" : "Michael Jordan", "points" : 30,"rebounds" : 3,"assists" : 4, "blocks" : 3, "submit_date" : "1996-10-11"}
{ "index" : { "_index" : "basketball", "_id" : "2" } }
{"team" : "Chicago","name" : "Michael Jordan","points" : 20,"rebounds" : 5,"assists" : 8, "blocks" : 4, "submit_date" : "1996-10-13"}
{ "index" : { "_index" : "basketball", "_id" : "3" } }
{"team" : "LA","name" : "Kobe Bryant","points" : 30,"rebounds" : 2,"assists" : 8, "blocks" : 5, "submit_date" : "2014-10-13"}
{ "index" : { "_index" : "basketball", "_id" : "4" } }
{"team" : "LA","name" : "Kobe Bryant","points" : 40,"rebounds" : 4,"assists" : 8, "blocks" : 6, "submit_date" : "2014-11-13"}
```
```shell
$ es -XPOST https://localhost:9200/_bulk --data-binary @twoteam_basketball.json
{"errors":false,"took":0,"items":[{"index":{"_index":"basketball","_id":"1","_version":1,"result":"created","_shards":{"total":2,"successful":1,"failed":0},"_seq_no":0,"_primary_term":1,"status":201}},{"index":{"_index":"basketball","_id":"2","_version":1,"result":"created","_shards":{"total":2,"successful":1,"failed":0},"_seq_no":1,"_primary_term":1,"status":201}},{"index":{"_index":"basketball","_id":"3","_version":1,"result":"created","_shards":{"total":2,"successful":1,"failed":0},"_seq_no":2,"_primary_term":1,"status":201}},{"index":{"_index":"basketball","_id":"4","_version":1,"result":"created","_shards":{"total":2,"successful":1,"failed":0},"_seq_no":3,"_primary_term":1,"status":201}}]}
```


<br>

> [!NOTE]
> team이라는 필드별로 묶어서 aggregation을 도출한다.
```shell
vi terms_aggs.json
```
```json
{
	"size" : 0,
	"aggs" : {
		"players" : {
			"terms" : {
				"field" : "team"
			}
		}
	}
}
```
```shell
$ es -XGET https://localhost:9200/_search?pretty --data-binary @terms_aggs.json
{
  "took" : 36,
  "timed_out" : false,
  "_shards" : {
    "total" : 2,
    "successful" : 2,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 6,
      "relation" : "eq"
    },
    "max_score" : null,
    "hits" : [ ]
  },
  "aggregations" : {
    "players" : {
      "doc_count_error_upper_bound" : 0,
      "sum_other_doc_count" : 0,
      "buckets" : [
        {
          "key" : "Chicago",
          "doc_count" : 2
        },
        {
          "key" : "LA",
          "doc_count" : 2
        }
      ]
    }
  }
}
```

<br>

```shell
vi stats_by_team.json
```
> [!NOTE]
> 팀별로 묶은 후, 점수별로 stats를 표시하라
```json
{
	"size" : 0,
	"aggs" : {
		"team_stats" : {
			"terms" : {
				"field" : "team"
			},
			"aggs" : {
				"stats_score" : {
					"stats" : {
						"field" : "points"
					}
				}
			}
		}
	}
}
```
```shell
$ es -XGET https://localhost:9200/_search?pretty --data-binary @stats_by_team.json
{
  "took" : 9,
  "timed_out" : false,
  "_shards" : {
    "total" : 2,
    "successful" : 2,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 6,
      "relation" : "eq"
    },
    "max_score" : null,
    "hits" : [ ]
  },
  "aggregations" : {
    "team_stats" : {
      "doc_count_error_upper_bound" : 0,
      "sum_other_doc_count" : 0,
      "buckets" : [
        {
          "key" : "Chicago",
          "doc_count" : 2,
          "stats_score" : {
            "count" : 2,
            "min" : 20.0,
            "max" : 30.0,
            "avg" : 25.0,
            "sum" : 50.0
          }
        },
        {
          "key" : "LA",
          "doc_count" : 2,
          "stats_score" : {
            "count" : 2,
            "min" : 30.0,
            "max" : 40.0,
            "avg" : 35.0,
            "sum" : 70.0
          }
        }
      ]
    }
  }
}
```

<br>

**출처**
- [ELK 스택 (ElasticSearch, Logstash, Kibana) 으로 데이터 분석](https://biz.inflearn.com/course/elk-%EC%8A%A4%ED%83%9D-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%B6%84%EC%84%9D/dashboard?cid=37069)