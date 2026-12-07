# 전문가 혼합(Mixture of Experts): 파라미터는 많이 두고 토큰마다 일부만 계산하는 모델 구조

> 분류: 기술 › AI·머신러닝 · 작성: 2026-12-01 · 실린 노트: [2026-12-01](../../../daily/2026-12-01.md) · [전체 색인](../../../README.md)

**한 줄 정의**: 라우터(Router)가 토큰마다 여러 전문가(Expert) 가운데 몇 개만 골라 계산하게 해서, 연산량은 작은 모델 수준으로 두고 전체 파라미터 수를 늘리는 구조입니다.

## 1. 왜 필요한가

언어 모델은 파라미터가 많을수록 더 많은 지식을 담을 수 있습니다.

그러나 모든 토큰이 모든 파라미터를 거치는 구조에서는 파라미터를 두 배로 늘리면 토큰 하나를 만드는 연산량도 두 배가 됩니다.

연산량이 늘면 응답 지연과 GPU 사용 시간이 함께 늘어나 토큰 하나의 비용이 올라갑니다.

전문가 혼합(Mixture of Experts, MoE)은 파라미터 수와 토큰당 연산량을 떼어 놓으려는 방법입니다.

토큰마다 모델의 일부만 계산하므로, 같은 연산량으로 더 큰 모델을 둘 수 있습니다.

## 2. 동작 원리

트랜스포머(Transformer) 층 안의 피드포워드 블록(Feed-Forward Block) 자리에 서로 다른 가중치를 가진 전문가 여러 개를 두고, 그 앞에 라우터라는 작은 네트워크를 둡니다.

라우터는 토큰마다 모든 전문가에 점수를 매기고 점수가 높은 k개(top-k)만 골라, 고른 전문가의 출력을 점수로 가중해 합칩니다.

Mixtral 8x7B 논문에 따르면 층마다 전문가가 8개이고 토큰마다 2개를 고르며, 토큰이 고를 수 있는 전체 파라미터는 47B 이지만, 추론 때 실제로 쓰는 활성 파라미터(Active Parameter)는 13B 입니다.

8×7B 가 56B 가 아니라 47B 인 이유는 어텐션 등 피드포워드 밖의 층은 전문가끼리 공유하기 때문입니다.

Switch Transformer 는 토큰마다 전문가 1개만 고르는 top-1 방식을 썼고, 전문가 하나가 한 배치에서 받을 수 있는 토큰 수를 '(배치 토큰 수 / 전문가 수) × 용량 계수(Capacity Factor)'로 제한했습니다.

학습 때는 토큰이 일부 전문가에만 몰리지 않도록 부하 균형 보조 손실(Load Balancing Auxiliary Loss)을 더해 고르게 나뉘도록 유도합니다.

## 3. 예시 장면

가상의 예약 서비스가 고객 문의 답변용으로 MoE 모델을 자체 GPU 서버에 띄운다고 가정합니다.

팀은 토큰당 활성 파라미터가 13B 라는 설명만 보고 13B 크기 모델용 GPU 한 장을 준비합니다.

모델을 올리려는 순간 메모리 부족 오류가 납니다: 계산은 13B 만 하지만 어느 토큰이 어느 전문가를 고를지 모르므로 47B 전체를 GPU 메모리에 올려 두어야 하기 때문입니다.

팀은 GPU 여러 장에 전문가를 나눠 올리는 전문가 병렬화(Expert Parallelism)로 바꾸고 나서야 서비스를 띄웁니다.

이후 부하 시험에서 특정 전문가가 놓인 GPU 만 사용률이 높게 나오는 것을 보고, 전문가 부하 분산 설정을 켜서 쏠림을 줄입니다(예시 장면이며 실제 사례가 아닙니다).

## 4. 실무에서 확인할 점

MoE 모델을 직접 띄우는 서비스라면 GPU 메모리는 활성 파라미터가 아니라 전체 파라미터 기준으로 계산하고, 그 위에 KV 캐시(KV Cache)용 메모리를 따로 잡습니다.

전문가 병렬화를 쓰면 층마다 토큰을 전문가가 있는 GPU 로 보내고 결과를 다시 모으는 all-to-all 통신이 생기므로, GPU 사이 연결 대역폭(NVLink · 네트워크)이 지연 시간을 좌우합니다.

NVIDIA Megatron-Core 문서는 최적화하지 않으면 전문가 병렬화의 all-to-all 통신이 학습 시간의 30~40% 를 차지할 수 있다고 적습니다.

배치가 클수록 여러 토큰이 서로 다른 전문가를 고르므로, 한 요청만 처리할 때보다 동시 요청이 많을 때 GPU 를 고르게 쓰기 쉽습니다.

AI API 로 MoE 모델을 호출하는 서비스라면 요금은 대체로 토큰 수 기준이므로, 내부 구조보다 응답 지연 분포와 문맥 길이 한도를 직접 재서 비교합니다.

## 5. 흔한 함정

활성 파라미터 수만 보고 GPU 를 고르면 모델이 메모리에 올라가지 않거나, 올라가도 KV 캐시 자리가 부족해 동시 요청 수가 크게 줄어듭니다.

용량 계수를 너무 낮게 잡으면 인기 전문가에 몰린 토큰이 용량을 넘겨 계산을 건너뛰게 되고(토큰 드롭, Token Dropping), 답변 품질이 떨어질 수 있습니다.

'활성 파라미터 수가 같은 밀집 모델(Dense Model)만큼 빠르다'는 설명을 '그 밀집 모델과 같은 메모리로 돌아간다'로 잘못 읽는 경우입니다. 실제로는 47B 전체를 메모리에 올려야 하므로, 13B 밀집 모델보다 메모리가 약 3.6배 듭니다.

## 용어 풀이

| 용어 | 뜻 |
|---|---|
| 전문가(Expert) | MoE 층 안에서 토큰을 처리하는 여러 피드포워드 블록 가운데 하나입니다. |
| 라우터(Router) | 토큰마다 각 전문가에 점수를 매기고 계산에 쓸 전문가를 고르는 작은 네트워크입니다. |
| 활성 파라미터(Active Parameter) | 토큰 하나를 계산할 때 실제로 곱셈에 쓰이는 파라미터의 수입니다. |
| 용량 계수(Capacity Factor) | 전문가 하나가 한 배치에서 받을 수 있는 토큰 수를 평균의 몇 배까지 허용할지 정하는 값입니다. |
| 부하 균형 보조 손실(Load Balancing Auxiliary Loss) | 학습 때 토큰이 전문가들에 고르게 나뉘도록 전체 손실에 더하는 항입니다. |
| 전문가 병렬화(Expert Parallelism) | 전문가를 여러 GPU 에 나눠 두고 토큰을 그 전문가가 있는 GPU 로 보내 계산하는 방식입니다. |
| all-to-all 통신(All-to-All Communication) | 모든 GPU 가 서로에게 데이터를 보내고 받는 집합 통신으로, 전문가 병렬화에서 토큰을 옮길 때 씁니다. |
| vLLM | 언어 모델 추론 서버를 띄우는 오픈소스 라이브러리로, --enable-expert-parallel 옵션으로 MoE 모델의 전문가를 여러 GPU 에 나눠 올립니다. |

## 더 읽을 자료

1. [Shazeer 외, Outrageously Large Neural Networks: The Sparsely-Gated Mixture-of-Experts Layer (arXiv 1701.06538)](https://arxiv.org/abs/1701.06538)
2. [Fedus 외, Switch Transformers (arXiv 2101.03961)](https://arxiv.org/abs/2101.03961)
3. [Jiang 외, Mixtral of Experts (arXiv 2401.04088)](https://arxiv.org/abs/2401.04088)
4. [Hugging Face 블로그, Mixture of Experts Explained](https://huggingface.co/blog/moe)
5. [NVIDIA Megatron-Core 문서, Mixture of Experts](https://docs.nvidia.com/megatron-core/developer-guide/latest/user-guide/features/moe.html)
6. [vLLM 문서, Expert Parallel Deployment](https://docs.vllm.ai/en/latest/serving/expert_parallel_deployment.html)
