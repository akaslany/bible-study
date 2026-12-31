# 우리 성경 공부

잠언, 전도서, 욥기, 요한복음, 사도행전, 로마서, 고린도전서, 고린도후서, 갈라디아서, 에베소서, 빌립보서, 골로새서를 한 장씩 읽고 문맥, 핵심 구절, 해석, 적용과 기도를 정리한 Jekyll 정적 사이트입니다.

- 공개 주소: https://akaslany.github.io/bible-study/
- 구성: Jekyll `studies` collection
- 공개 기록: 260개(잠언 31, 전도서 12, 욥기 42, 요한복음 41, 사도행전 28, 로마서 16, 고린도전서 16, 고린도후서 13, 갈라디아서 6, 에베소서 6, 빌립보서 4, 골로새서 4, 데살로니가전서 5, 데살로니가후서 3, 디모데전서 6, 디모데후서 4, 디도서 3, 빌레몬서 1, 히브리서 13, 야고보서 5, 베드로전서 1)

## 원본 갱신

원본 묵상 보고서는 이 저장소 밖의 비공개 아카이브에 보존합니다. 공개 사본은 다음 명령으로 다시 생성합니다.

```bash
BIBLE_STUDY_SOURCE="$HOME/bible/2026" python3 scripts/import_studies.py
python3 tests/test_site.py
```

변환 과정은 성경별 읽기 시리즈, 필수 섹션, 원본 SHA-256 불변성을 검사하고 공개 페이지에서 자동화용 파일명 문구를 제거합니다. 요한복음 2026-04-30 자료는 2026-05-01 자료와 날짜·파일명 외 본문이 동일하여 중복 공개하지 않습니다.

## 로컬 빌드 검증

```bash
docker run --rm -v "$PWD:/srv/jekyll" -w /srv/jekyll \
  jekyll/jekyll:4.2.2 \
  sh -lc 'jekyll build --trace --baseurl /bible-study'
python3 tests/check_built_site.py
```
