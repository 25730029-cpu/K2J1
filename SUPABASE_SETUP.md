# 책방틈 Supabase 연동 안내

## 프로젝트 설정

- 프로젝트 URL과 공개용 키는 `js/supabase-config.js`에 설정합니다.
- Supabase Auth의 이메일 로그인을 사용합니다. 이메일 인증이 켜져 있으면 가입 후 확인 메일의 링크를 눌러야 합니다.
- Supabase 인증 설정의 Site URL과 Redirect URLs에 [책방틈 GitHub Pages](https://25730029-cpu.github.io/K2J1/) 주소를 등록합니다.

## 데이터 저장

| 구분 | 저장 위치 |
| --- | --- |
| 프로필·후기·방문 기록·저장 코스·좋아요·최근 본 책방·설정 | Supabase의 `profiles`, `reviews`, `visits`, `saved_courses`, `course_likes`, `recent_views`, `user_settings` |
| 공개 코스 | Supabase의 `public_courses`. 좋아요 수는 `get_course_like_counts()`로 조회합니다. |
| 즐겨찾기 | 계정별 브라우저 LocalStorage |

## 후기 공개 및 집계

`reviews` 테이블의 직접 조회는 작성자 본인으로 제한합니다. 후기 본문과 닉네임은 공개 조회 함수를 통해 비로그인 방문자와 다른 계정에도 표시됩니다. 공개 조회 결과에는 사용자 ID와 이메일이 포함되지 않습니다.

| 함수 | 역할 |
| --- | --- |
| `get_bookstore_reviews(p_bookstore_id)` | 해당 책방의 후기 글, 키워드, 닉네임, 작성일, 방문 횟수를 조회합니다. |
| `get_bookstore_review_stats()` | 책방별 후기 수와 키워드 선택 횟수를 집계합니다. |

현재 프로젝트에는 `reviews.tags`의 `jsonb` 형식에 맞춘 후기 함수가 적용되어 있습니다. 동일한 스키마로 새 환경을 설정할 때는 [supabase/review_stats.sql](supabase/review_stats.sql)을 실행합니다.

## Edge Functions

| 함수 | 역할 |
| --- | --- |
| `delete-account` | 회원 탈퇴를 서버에서 처리합니다. |
| `search-nearby` | 카카오 로컬 API로 주변 장소를 검색합니다. API 키는 Supabase Secrets의 `KAKAO_REST_API_KEY`에 설정합니다. |
