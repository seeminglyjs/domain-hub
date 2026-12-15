# 양자화(Quantization): 가중치를 적은 비트로 저장해 GPU 메모리와 메모리 대역폭을 줄이기

> 분류: 기술 › AI·머신러닝 · 작성: 2026-12-10 · 실린 노트: [2026-12-10](../../../daily/2026-12-10.md) · [전체 색인](../../../README.md)

**한 줄 정의**: 모델 가중치를 16비트 실수 대신 8비트나 4비트 정수로 저장해, 같은 GPU 에 더 큰 모델이나 더 많은 동시 요청을 올리는 기법입니다.

## 1. 왜 필요한가

80억 개 파라미터를 가진 언어 모델을 bf16(16비트 부동소수점 형식)으로 띄우면 가중치만 약 16GB 를 차지합니다.

24GB GPU 한 장에 이 모델을 올리면 남는 메모리는 약 8GB 입니다.

이 남은 자리에 요청마다 늘어나는 KV 캐시(KV Cache, 앞선 토큰의 계산 결과를 보관하는 메모리)가 들어가야 하므로 동시 요청 수가 크게 제한됩니다.

또한 토큰을 하나 만들 때마다 GPU 는 가중치 전체를 메모리에서 읽어야 하므로, 가중치가 클수록 토큰당 지연 시간도 늘어납니다.

양자화는 가중치를 더 적은 비트로 저장해 이 두 문제를 함께 줄이는 방법입니다.

## 2. 동작 원리

양자화는 실수 값 여러 개를 하나의 축척 값(Scale)과 작은 정수들로 나타냅니다.

예를 들어 -0.8 에서 0.8 사이의 가중치 묶음을 4비트 정수 16단계로 나누면, 원래 값은 축척 값 곱하기 정수로 근사됩니다(예시 수치).

축척 값을 행렬 전체에 하나만 두면 오차가 커지므로, 보통 가중치를 수십~수백 개 단위 그룹으로 나누어 그룹마다 축척 값을 둡니다.

가중치만 줄이는 방식을 W4A16(4비트 가중치, 16비트 활성값)처럼 적고, 활성값까지 줄이는 방식을 W8A8 처럼 적습니다.

작은 배치(배치 크기 4 이하)로 토큰을 생성할 때는 연산보다 가중치를 메모리에서 읽는 시간이 지연을 좌우하는 메모리 바운드(Memory-bound) 상태가 됩니다. 이때는 가중치만 줄이는 방식이 속도를 크게 개선합니다.

배치가 16 이상으로 커지면 연산량도 지연을 좌우하므로, 활성값까지 낮은 정밀도로 계산하는 방식이 함께 고려 대상이 됩니다.

단순 반올림만으로는 정확도가 떨어지므로, 학습 후 양자화(Post-Training Quantization)는 보정 데이터(Calibration Data)를 모델에 흘려 오차를 줄입니다. GPTQ 는 2차 미분 정보를 근사해 한 층씩 남은 가중치를 보정하고, AWQ 는 활성값이 큰 채널의 가중치를 축척으로 키워 중요한 약 1% 가중치의 오차를 줄입니다.

## 3. 예시 장면

가상의 숙박 예약 서비스가 문의 응답용 언어 모델(80억 파라미터)을 24GB GPU 한 장에 직접 띄웠다고 가정합니다.

09:00 에 bf16 으로 띄운 모델은 가중치만 약 16GB 를 차지하고, 문맥 4천 토큰 요청이 몇 개 동시에 들어오자 KV 캐시 자리가 부족해 요청이 대기열에서 기다리기 시작합니다.

10:00 에 팀은 INT4 AWQ 체크포인트로 바꿉니다. NVIDIA 문서 기준으로 이 형식은 가중치를 원래 크기의 약 25% 로 줄이므로, 가중치는 약 4~5GB 가 됩니다.

남은 메모리가 늘어나 같은 GPU 에서 동시에 처리하는 요청 수가 늘고, 토큰당 지연도 줄어듭니다.

11:00 에 팀은 미리 준비한 실제 문의 200건 평가 묶음으로 두 모델의 답을 비교하고, 환불 규정처럼 숫자가 들어가는 답의 정확도가 유지되는지 확인한 뒤에 트래픽을 옮깁니다(장면의 수치는 예시입니다).

## 4. 실무에서 확인할 점

모델을 직접 띄우는 서비스라면 먼저 nvidia-smi 로 가중치가 차지하는 메모리와 KV 캐시에 남는 메모리를 나누어 확인합니다.

지연 시간은 첫 토큰까지의 시간과 토큰당 시간으로 나누어 측정해야 하며, 양자화는 주로 토큰당 시간을 줄입니다.

평균 배치 크기를 확인합니다. 배치가 작으면 가중치만 줄이는 INT4 방식이 유리하고, 배치가 크면 FP8 처럼 계산까지 낮은 정밀도로 하는 방식이 유리합니다. NVIDIA 문서는 FP8 을 먼저 시도하라고 권합니다.

Hugging Face Transformers 로 이미 양자화된 체크포인트를 받으면 config.json 의 quantization_config 에 어떤 방식인지 적혀 있으므로, 배포 전에 이 값을 확인합니다.

품질은 공개 벤치마크 점수가 아니라 실제 요청 표본으로 원래 모델과 나란히 비교해 판단합니다.

AI API 만 호출하는 서비스라면 양자화 방식을 직접 정할 일은 없지만, 제공 업체가 같은 모델 이름으로 양자화 버전을 따로 팔 때 가격과 품질 차이를 같은 방식으로 비교합니다.

```python
from transformers import AutoModelForCausalLM, BitsAndBytesConfig

# 전체 정밀도 체크포인트를 불러오면서 4비트로 양자화한다
quantization_config = BitsAndBytesConfig(load_in_4bit=True)
model = AutoModelForCausalLM.from_pretrained(
    "<모델 이름>",
    quantization_config=quantization_config,
)
```

*Hugging Face Transformers 문서 Quantization overview 의 불러오는 중 양자화 예시를 줄여 옮겼습니다.*

## 5. 흔한 함정

GGUF(llama.cpp 계열의 양자화 모델 파일 형식) 파일을 Transformers 로 불러오면 대부분 전체 정밀도로 풀리므로, 메모리는 양자화하지 않은 모델만큼 듭니다. 파일 크기만 보고 GPU 를 정하면 메모리가 부족해집니다.

배치가 큰 서비스에서 가중치만 줄이는 방식을 쓰면 메모리는 줄지만 속도 이득은 기대보다 작을 수 있습니다. 병목이 메모리 읽기에서 연산으로 옮겨 가기 때문입니다.

보정 데이터가 실제 입력과 크게 다르면(예: 영어 문서로 보정한 모델에 한국어 질문을 넣는 경우) 특정 유형의 답에서 품질이 떨어질 수 있습니다. 이 경우는 가정(검증 필요)이므로 실제 요청 표본으로 확인해야 합니다.

## 용어 풀이

| 용어 | 뜻 |
|---|---|
| 양자화(Quantization) | 실수 값을 더 적은 비트의 정수와 축척 값으로 근사해 저장하는 기법입니다. |
| 메모리 바운드(Memory-bound) | 연산보다 메모리에서 데이터를 읽는 시간이 처리 속도를 좌우하는 상태입니다. |
| 학습 후 양자화(Post-Training Quantization) | 다시 학습하지 않고 이미 학습한 모델의 가중치를 양자화하는 방식입니다. |
| 보정 데이터(Calibration Data) | 양자화 오차를 줄이려고 모델에 흘려 활성값 분포를 재는 작은 입력 묶음입니다. |
| GPTQ | 2차 미분 정보를 근사해 한 층씩 가중치를 양자화하고 남은 가중치를 보정하는 방법입니다. |
| AWQ | 활성값이 큰 채널을 중요한 가중치로 보고 축척을 조정해 그 오차를 줄이는 양자화 방법입니다. |
| FP8 | 8비트 부동소수점 형식으로, 가중치와 활성값을 함께 낮은 정밀도로 계산할 때 씁니다. |
| GGUF | llama.cpp 계열 도구가 쓰는 양자화 모델 파일 형식입니다. |

## 더 읽을 자료

1. [Hugging Face Transformers 문서 — Quantization overview](https://huggingface.co/docs/transformers/main/en/quantization/overview)
2. [NVIDIA Model Optimizer — Best practices to choose the right quantization methods](https://nvidia.github.io/Model-Optimizer/pr-preview/pr-1170/guides/_choosing_quant_methods.html)
3. [GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers (ICLR 2023)](https://arxiv.org/abs/2210.17323)
4. [AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration (MLSys 2024)](https://arxiv.org/abs/2306.00978)
