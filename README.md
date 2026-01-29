# 주간 프로그래밍 AI 랭킹 (ai-top5)

이 템플릿을 GitHub 저장소 **ai-top5**에 올리고 GitHub Pages를 켜면 사이트가 생성됩니다.

## 0) '레포 루트'가 뭐예요?
GitHub 저장소에서 **처음 보이는 최상단**(파일 목록이 보이는 화면)이 '레포 루트'입니다.  
이 템플릿의 `index.html`, `weekly.json` 등이 **그 최상단에 그대로** 올라가면 됩니다.

## 1) 저장소 만들기
- GitHub에서 New repository → 이름: `ai-top5` → Public → Create

## 2) 업로드 (가장 쉬운 방법)
- 저장소 화면에서 **Add file → Upload files**
- 이 ZIP을 풀어서 나온 파일/폴더를 **통째로 드래그&드롭**
- Commit changes

업로드 후 최상단에 이런 구조가 보이면 성공:
```
index.html
weekly.json
assets/
scripts/
.github/
archive/
```

## 3) GitHub Pages 켜기
- Settings → Pages
- Branch: `main` / folder: `/ (root)` 선택 → Save
- 몇 분 뒤 사이트 주소:
  https://koreasaint.github.io/ai-top5/

## 4) 자동 업데이트 켜기 (선택)
이 템플릿은 GitHub Actions가 매주 월요일 09:00(KST)에 업데이트하도록 준비되어 있습니다.
단, OpenAI API 키가 필요합니다.

- Settings → Secrets and variables → Actions → New repository secret
- Name: `OPENAI_API_KEY`
- Value: 본인 OpenAI API 키

그리고 Actions 탭에서 **Weekly Update**를 수동 실행(workflow_dispatch)해보면 바로 갱신됩니다.
