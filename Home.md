Welcome to the jhk-pubg_project wiki!

## Table Structure
각 테이블 구조는 아래와 같다.
```
tournament_info
├── id
└── createdAt

tournament_match
├── createdAt
└── matchId

match_participant
├── player_id
├── team_rank
├── dbnos
├── assists
├── boosts
├── damage_dealt
├── headshot_kills
├── heals
├── kill_streaks
├── kills
├── longest_kill
├── revives
├── team_kills
├── time_survived
└── matchId
```

tournament_info 지금까지 진행된 전체 토너먼트에 대한 각 매치의 id와 생성 날짜<br/>
tournament_match 해당 매치에 대한 각 경기의 id와 생성 날짜<br/>
match_participant 각 경기의 선수 정보