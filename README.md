# 위키 업로드 가이드

이 폴더에는 GitHub Wiki에 업로드할 파일들이 준비되어 있습니다.

## 업로드 방법

### 1단계: GitHub에서 Wiki 활성화

1. GitHub 리포지토리 페이지로 이동
2. 상단 탭에서 "Settings" 클릭
3. 좌측 사이드바에서 "Features" 섹션 찾기
4. "Wikis" 체크박스 활성화
5. "Save" 클릭

### 2단계: Wiki에 파일 업로드

#### 방법 A: 웹 인터페이스 (권장)

1. 리포지토리 페이지에서 "Wiki" 탭 클릭
2. 각 파일에 대해:
   - "New Page" 버튼 클릭
   - 페이지 제목 입력 (예: "Technical-Documentation")
   - 파일 내용 복사하여 붙여넣기
   - "Save Page" 클릭

#### 방법 B: Git을 통한 업로드

```bash
# 위키 저장소 클론 (리포지토리 이름 확인 필요)
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.wiki.git
cd YOUR_REPO.wiki

# 이 폴더의 파일들을 복사
cp ../wiki_files/*.md .
cp ../wiki_files/*.png .

# 커밋 및 푸시
git add .
git commit -m "Add documentation from docs/ folder"
git push origin master
```

## 파일 목록

- `Technical-Documentation.md` - 기술 문서
- `Model-Comparison.md` - 모델 비교 분석
- `AI-ML-Best-Practices.md` - AI/ML 모범 사례
- `README-KR.md` - 한국어 문서
- `model_comparison.png` - 모델 비교 이미지

## 주의사항

- 이미지 경로는 위키에 이미지를 직접 업로드한 후 수정해야 할 수 있습니다
- `../runs/` 같은 상대 경로는 위키에서 작동하지 않으므로 이미지를 위키에 직접 업로드하세요
- 위키 홈페이지는 "Pages" 메뉴에서 설정할 수 있습니다

