![image](https://github.com/user-attachments/assets/679dded5-66f3-416b-8efc-ae00c9c01c66)

## 1. visual studio 에서 python 을 먼저 설치

## 2. jinja2, pyinstaller 등 필요한 모듈을 설치

`pip install jinja2`
`pip install pyinstaller`

## 3. 독립형 애플리케이션 실행 파일 생성

python 은 인터프리터 언어이기 때문에 독립형 실행 파일을 만들기 위해 pyinstaller 를 이용
project root 위치에서 visual studio console 을 열어서 아래의 명령 실행

`pyinstaller --onefile main.py`
