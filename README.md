# 가계부 + 카드관리 앱

## 배포 방법 (Vercel, 무료)

### 1단계 — GitHub에 올리기

1. [github.com](https://github.com) 접속 → 로그인
2. 우측 상단 **+** 버튼 → **New repository** 클릭
3. Repository name: `my-ledger` 입력 → **Create repository**
4. 생성된 페이지에서 **uploading an existing file** 클릭
5. 이 폴더 안의 파일들을 **모두 선택해서 드래그 앤 드롭**
   - `index.html`
   - `package.json`
   - `vite.config.js`
   - `src/` 폴더
   - `public/` 폴더
6. **Commit changes** 클릭

### 2단계 — Vercel 배포

1. [vercel.com](https://vercel.com) 접속
2. **Continue with GitHub** 로 로그인
3. **Add New Project** 클릭
4. 방금 만든 `my-ledger` 저장소 선택 → **Import**
5. 설정 그대로 두고 **Deploy** 클릭
6. 1~2분 후 ✅ 배포 완료 → 고유 URL 생성됨
   예: `https://my-ledger-xxx.vercel.app`

### 3단계 — 아이폰 홈 화면에 추가

1. 아이폰 **Safari**에서 위 URL 접속
2. 하단 **공유 버튼** (□↑) 탭
3. **"홈 화면에 추가"** 탭
4. 이름 확인 후 **추가** 탭
5. 홈 화면에 앱 아이콘 생성 완료 🎉

---

## 데이터 저장
- 데이터는 각 기기의 **localStorage**에 저장됩니다
- 폰과 PC에서 **공유하려면** Supabase 연동이 필요합니다 (추가 작업)
- 같은 기기에서는 브라우저를 닫아도 데이터가 유지됩니다

## 로컬에서 실행 (선택사항)
```bash
npm install
npm run dev
```
브라우저에서 http://localhost:5173 접속
