
1. 모델 설정: **T5-small 모델**을 사용하여 영어 문법 오류 수정 작업을 수행할 수 있도록 설정합니다. T5-small 모델은 T5의 경량화 된 모델로, 학습 및 추론 속도가 빠르며 메모리 사용량이 적기 때문입니다.
2. 데이터셋 로드: text-to-text 형식으로 학습하는 모델의 특성상 문장 데이터셋이 필요합니다. 틀린 문장(modified)과 교정된 문장(sentence)을 가진 데이터셋, **'juancavallotti/multilingual-gec'** 을 사용했습니다.
3. 데이터 전처리: 불필요한 열을 제거하고, 문장을 토큰화하여 T5 모델에 입력 가능한 형태로 전처리합니다. 기존 데이터에 {교정된 문장, 교정된 문장} 데이터를 Concatenate하여 Data Augmentation을 수행합니다.
4. 훈련 및 평가: Seq2SeqTrainer를 사용하여 모델을 훈련하고 평가합니다. 모델을 학습시키고 성능을 평가하여 최적의 성능을 얻습니다.
5. 모델 저장: 가장 낮은 Loss를 가진 모델을 선택하여 Hugging Face에 'gec-fine-tuned'로 업로드합니다.
6. Pipeline 활용: Hugging Face의 pipeline을 사용하여 미리 훈련된 모델 'gec-fine-tuned'를 활용하여 문법 오류 수정 작업을 쉽게 수행합니다.
7. 서버 연결: 파이썬 fast api를 이용해 빠르게 교정된 문장을 사용자에게 제공합니다.