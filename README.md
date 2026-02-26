# VibeVoice 기술 이해하기

2026년 2월 25일 matdaAIga 밋업에서 진행한 VibeVoice 활용 가이드 세션의 발표 자료를 정리한 페이지입니다.

VibeVoice는 ASR(듣기), Realtime(실시간 말하기), TTS(표현력/대화 생성) 3가지 축으로 이해하면 빠릅니다.

ASR: 긴 회의/강의를 문맥을 유지한 채로 전사하고 화자/시간(Who/When)까지 구조화해 기록

Realtime: “다 생각한 뒤 말하기”가 아니라 “생각하면서 말하기”로 첫 음성 시작 지연을 크게 줄임 (0.3초 수준)

TTS: 여러 화자의 대화를 만들고 턴테이킹(끼어듦/멈춤/넘김)을 자연스럽게 설계해 콘텐츠 제작 범위를 확장


##  VibeVoice ASR 데모 링크
https://9db0ce071b2b6a746a.gradio.live/
1. 데모 링크 접속
2. 음성파일 업로드 혹은 직접 녹음
3. 전문용어나 고유명사 있으면 Context에 추가
4. 실행 -> 결과에서 화자 분리/타임스탬프/오디오 세그먼트 정확한지 확인
5. 결과 텍스트, 자막이 생성되면 다운로드하여 활용

## Realtime 데모 링크(Colab)
https://colab.research.google.com/github/microsoft/VibeVoice/blob/main/demo/vibevoice_realtime_colab.ipynb
1. 링크 열고 노트북 상단부터 셀을 순서대로 실행
2. 텍스트 채워넣고 화자 선택 
3. 실행 후 오디오 출력 확인
4. 다른 긴 문장도 넣어 실행해서 말이 빨리 시작되는 것을 체감하기

## 📚 VibeVoice 참고문헌
- https://bit.ly/vibevoice

## Responsible AI에 대해 더 알아보고 싶다면
- https://bit.ly/ms-responsible