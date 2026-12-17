# HNSW(Hierarchical Navigable Small World) 인덱스와 근사 최근접 이웃 검색(Approximate Nearest Neighbor Search): 임베딩 수백만 개에서 가까운 벡터를 빠르게 찾기

> 분류: 기술 › AI·머신러닝 · 작성: 2026-12-17 · 실린 노트: [2026-12-17](../../../daily/2026-12-17.md) · [전체 색인](../../../README.md)

**한 줄 정의**: 벡터를 여러 층의 그래프로 이어 두고 위층에서 아래층으로 내려가며 가까운 이웃만 따라가, 모든 벡터와 거리를 재지 않고 가까운 벡터를 찾는 인덱스입니다.

**그날 소식과 연결**: 그날 소식 가운데 Patroni 5.0.0 처럼 PostgreSQL 운영 도구 소식이 있어, PostgreSQL 안에서 벡터 검색을 돌릴 때 메모리와 인덱스 빌드를 함께 살펴봅니다.

## 1. 왜 필요한가

쇼핑몰이 상품 설명 300만 건을 임베딩(Embedding, 글의 뜻을 숫자 배열로 바꾼 값)으로 저장했다고 가정합니다.

사용자가 "가벼운 여름 운동화"를 검색하면, 질문 벡터와 가장 가까운 상품 벡터 10개를 찾아야 합니다.

인덱스가 없으면 DB 는 300만 개 벡터와 하나씩 거리를 계산하고 정렬합니다.

예시 수치로 1,536차원 float 벡터 하나는 약 6KB 이므로, 한 번 검색에 약 18GB 를 읽고 수십억 번 곱셈을 합니다.

검색 증강 생성(RAG, Retrieval-Augmented Generation)처럼 AI 호출마다 이 검색을 앞에 붙이면 응답 지연과 DB CPU 가 함께 커집니다.

## 2. 동작 원리

근사 최근접 이웃 검색은 정확한 상위 10개 대신 "거의 맞는" 상위 10개를 훨씬 적은 계산으로 찾는 방식입니다.

HNSW 는 벡터마다 가까운 이웃 몇 개를 간선으로 이은 그래프를 만듭니다.

벡터마다 올라갈 최고 층을 확률로 정하며, 위층으로 갈수록 확률이 지수적으로 줄어 위층에는 소수의 벡터만 남습니다.

검색은 맨 위층의 진입점에서 시작해 질문 벡터에 더 가까운 이웃으로 옮겨 가고, 더 가까워지지 않으면 한 층 아래로 내려갑니다.

맨 아래층에서는 후보 목록(크기 ef_search)을 유지하며 이웃을 넓게 살피고, 그중 가까운 순서로 결과를 돌려줍니다.

원 논문은 층을 나눈 덕분에 검색 비용이 데이터 수에 대해 로그에 가깝게 늘어난다고 설명합니다.

## 3. 예시 장면

가상의 예약 서비스가 숙소 후기 200만 건으로 "조용한 숙소" 검색을 만든다고 가정합니다.

1단계로 후기 임베딩을 PostgreSQL 의 pgvector(PostgreSQL 에 벡터 자료형과 벡터 인덱스를 더하는 확장) 열에 넣고 HNSW 인덱스를 만듭니다.

2단계로 인덱스 빌드 중 그래프가 maintenance_work_mem 에 들어가지 않으면 pgvector 가 NOTICE 를 남기고 빌드가 크게 느려집니다.

3단계로 서비스를 열고 보니 ef_search 기본값 40 에서 정확한 검색과 비교한 재현율(Recall)이 목표보다 낮게 나옵니다.

4단계로 ef_search 를 올려 재현율을 맞추고, 대신 늘어난 검색 지연을 p95 지표로 확인합니다.

## 4. 실무에서 확인할 점

pgvector 의 HNSW 인덱스 옵션은 m(층마다 이을 최대 이웃 수, 기본 16)과 ef_construction(빌드 때 후보 목록 크기, 기본 64)입니다.

검색 정확도는 세션 설정 hnsw.ef_search(기본 40)로 조절하며, 값을 높이면 재현율이 오르고 속도가 떨어집니다.

인덱스 빌드는 그래프가 maintenance_work_mem 에 들어갈 때 빠르므로, 빌드 세션에서만 값을 올리고 서버 전체 메모리를 넘지 않게 합니다.

빌드 진행은 pg_stat_progress_create_index 로 보고, 병렬 빌드 수는 max_parallel_maintenance_workers 로 정합니다.

재현율은 같은 질문을 인덱스 없이 정확 검색한 결과와 비교해 직접 측정하고, EXPLAIN 으로 쿼리가 실제로 HNSW 인덱스를 쓰는지 확인합니다.

벡터 열과 인덱스는 버퍼 캐시를 크게 차지하므로, 일반 테이블과 같은 DB 에 둘 때 shared_buffers 와 컨테이너 메모리 제한을 함께 봅니다.

```sql
CREATE INDEX ON items USING hnsw (embedding vector_cosine_ops);

CREATE INDEX ON items USING hnsw (embedding vector_l2_ops) WITH (m = 16, ef_construction = 64);

SET hnsw.ef_search = 100;
```

*pgvector README 의 HNSW 절에 있는 인덱스 생성 · 옵션 · 검색 설정 예를 줄여 옮겼습니다.*

## 5. 흔한 함정

첫째, WHERE 조건을 붙인 검색에서 결과가 LIMIT 보다 적게 나옵니다. 인덱스가 ef_search 개 후보를 찾은 뒤에 조건으로 거르기 때문이며, pgvector 는 반복 인덱스 스캔(hnsw.iterative_scan)으로 이 문제를 줄입니다.

둘째, 인덱스를 만들 때 쓴 연산자 클래스와 쿼리의 거리 연산자가 다르면 인덱스를 쓰지 않습니다. vector_cosine_ops 로 만들었다면 쿼리도 코사인 거리 연산자를 써야 합니다.

셋째, m 과 ef_construction 을 크게 올리면 빌드 시간과 인덱스 크기가 크게 늘지만 재현율이 그만큼 오르지 않을 수 있습니다. 실제 규모 데이터로 재현율과 지연을 함께 재고 정합니다.

## 용어 풀이

| 용어 | 뜻 |
|---|---|
| 임베딩(Embedding) | 글이나 이미지의 뜻을 고정 길이 숫자 배열로 바꾼 값이며, 뜻이 가까우면 벡터 사이 거리도 가깝습니다. |
| 근사 최근접 이웃 검색(Approximate Nearest Neighbor Search) | 정확도를 조금 양보하고 계산량을 크게 줄여 가까운 벡터를 찾는 검색 방식입니다. |
| 재현율(Recall) | 정확한 검색 결과 상위 k개 가운데 근사 검색이 찾아낸 비율입니다. |
| pgvector | PostgreSQL 에 벡터 자료형과 HNSW · IVFFlat 인덱스를 더하는 오픈소스 확장입니다. |
| IVFFlat | 벡터를 여러 묶음으로 나눈 뒤 가까운 묶음만 살피는 pgvector 의 다른 인덱스이며, 빌드가 빠르고 메모리를 적게 쓰지만 HNSW 보다 속도와 재현율의 균형이 낮습니다. |
| 연산자 클래스(Operator Class) | 인덱스가 어떤 거리 계산(L2 · 내적 · 코사인)을 기준으로 만들어지는지 정하는 PostgreSQL 설정입니다. |
| 검색 증강 생성(RAG, Retrieval-Augmented Generation) | AI 모델에 질문을 보내기 전에 관련 문서를 검색해 함께 넣어 답을 만들게 하는 방식입니다. |

## 더 읽을 자료

1. [Malkov · Yashunin, Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs (arXiv)](https://arxiv.org/abs/1603.09320)
2. [pgvector README (HNSW 절)](https://github.com/pgvector/pgvector)
3. [Crunchy Data, HNSW Indexes with Postgres and pgvector](https://www.crunchydata.com/blog/hnsw-indexes-with-postgres-and-pgvector)
