# 링크드인 챌린지

주차별 LinkedIn 글 링크 제출 현황 대시보드. 정적 페이지(`index.html`) + Supabase(`linkedin-challenge` 프로젝트).

- 참가자는 이름을 고르고 글 링크만 제출합니다. 게시일은 링크 속 글 번호에서 계산합니다(서버에서도 다시 계산).
- 방문자는 제출만 할 수 있고, 수정·삭제·명단 변경은 Supabase 대시보드에서 합니다.

## 운영 (Supabase SQL Editor)

```sql
-- 기간 바꾸기
update challenge_config set start_date = '2026-11-30', weeks = 8 where id = 1;
-- 참가자 추가 / 빼기(기록은 남음)
insert into challenge_members (name, sort) values ('홍길동', 8);
update challenge_members set active = false where name = '홍길동';
-- 잘못 올라온 글 지우기
delete from challenge_posts where url = 'https://www.linkedin.com/...';
```

`claude-artifact/`는 claude.ai 아티팩트 버전 원본이며 배포에서 제외됩니다.
