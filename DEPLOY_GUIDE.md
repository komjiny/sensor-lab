# 🚀 GitHub Pages 배포 가이드 (선생님용)

## 준비물
- GitHub 계정 (없으면 github.com에서 무료 가입)
- 이 폴더의 파일들 (index.html, README.md)

---

## STEP 1: 새 저장소(Repository) 만들기

1. github.com 로그인
2. 우측 상단 **[+]** → **[New repository]** 클릭
3. Repository name: `sensor-lab` 입력
4. **Public** 선택 (학생들이 접속할 수 있어야 함)
5. **[Create repository]** 클릭

---

## STEP 2: 파일 업로드

방법 A (웹에서 바로 업로드):
1. 저장소 메인 페이지에서 **[uploading an existing file]** 클릭
2. `index.html`, `README.md` 파일을 드래그&드롭
3. 하단 **[Commit changes]** 클릭

방법 B (Git 사용):
```bash
cd sensor-lab
git init
git add .
git commit -m "초기 배포: 센서 실험실 앱"
git remote add origin https://github.com/your-username/sensor-lab.git
git push -u origin main
```

---

## STEP 3: GitHub Pages 활성화

1. 저장소 상단 **[Settings]** 탭 클릭
2. 왼쪽 메뉴 **[Pages]** 클릭
3. Source 섹션에서:
   - Branch: **main** 선택
   - 폴더: **/ (root)** 선택
4. **[Save]** 클릭
5. 1~3분 기다리면 배포 완료!

---

## STEP 4: 학생들에게 링크 공유

배포된 주소:
```
https://[your-username].github.io/sensor-lab
```

예시:
```
https://kim-teacher.github.io/sensor-lab
```

이 링크를 학급 채팅방, LMS, 칠판 QR코드 등으로 공유하세요!

---

## API 키 안내 (선택사항)

학생들이 AI 질문 도우미를 사용하려면 API 키가 필요해요.

**옵션 1: 선생님이 하나의 키를 공유**
- console.anthropic.com에서 발급
- 수업 시간에만 임시로 공유
- 수업 후 키를 재발급(rotate)해서 보안 유지

**옵션 2: 학생 개인 키 사용**
- 각 학생이 개인 계정으로 발급
- 무료 크레딧 $5 제공 (충분히 사용 가능)

> ⚠️ API 키는 브라우저에만 저장되며 서버로 전송되지 않아 안전합니다.

---

## 자주 묻는 질문

**Q: 인터넷 없이도 되나요?**
A: index.html만 있으면 인터넷 없이도 실행 가능합니다. 단, AI 질문 도우미는 인터넷 필요.

**Q: 스마트폰에서도 되나요?**
A: 네! 반응형 레이아웃으로 스마트폰/태블릿에서도 작동합니다.

**Q: 앱 내용을 수정하고 싶어요.**
A: index.html 파일을 메모장(또는 VS Code)으로 열어 수정 후 다시 업로드하면 됩니다.
