# 팀 소개 
- 티머치토커 (T Much Talker, TMT)
김설하 (IN**T**J), 여다희 (IN**T**P), 윤우중 (IS**T**P)   
’하이라이톡’ 프로젝트를 만드는, T성분 많은 사람들!

## 팀 문화
- 매일 아침 9시 30분 작업 내용을 공유하는 스크럼 회의를 진행해요.
- 팀의 목표를 위해 지연되는 작업에 대해 혼자만의 문제로 여기지 않고 적극 도움을 요청하며 상황을 공유해요.
- 부정적인 언어를 사용하지 않아요.
- 프로젝트에 대한 아이디어가 탁자에 올라왔다면 혼자만의 의견이 아니라 모두의 안건처럼 여깁니다. 어떠한 의견, 아이디어에 보완점이 있다면 그에 대한 문제 해결 방향을 함께 고민해요.
- 다른 사람의 코드를 수정하거나, 코드 전역적으로 영향을 끼칠 수 있는 내용은 사소한 것이더라도 공유해서 오해를 줄여요.
- 개발할 땐 집중하고 쉴 땐 쉬자 - 토요일은 디스코드 꺼도 되는 날! 급한 연락은 카톡으로~ 개발에 집중하는 시간은 개발에 전념하고, 리프레시를 위한 OFF 시간을 가져요.

## 김설하
https://github.com/zldnlto

## 여다희
https://github.com/yeodahui

## 윤우중
https://github.com/woojoung1217

# 협업 방식


1. 이슈 작성 (→ 이슈 넘버 #n)  
2. Feat/#n 으로 브랜치 생성 후 작업 
3. PR 전에 할 일
- develop 브랜치를 우선 최신화
git switch develop → git pull origin develop 
- 작업 브랜치로 가서 rebase 
git switch Feat/#2 → git rebase develop 
- rebase 마친 작업 브랜치를 remote에 푸시
git push origin Feat/#2
4. PR에 대한 팀원의 리뷰 확인 후 셀프로 머지 (옵션은 가능한 한 rebase and merge 이용) 
