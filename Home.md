# TopGun (가칭)

## 개요

웹 기반 게임으로 방향을 정했으며 최대 4 VS 4 까지 가능한 데스매치 슈팅 게임입니다. 웹 게임인 만큼 접근성을 쉽게 하기 위해 간단한 회원가입만 마치면 누구나 즐길 수 있는 게임을 기획했습니다. 

<img width="603" alt="image" src="https://user-images.githubusercontent.com/12953393/191226459-380ca744-61e8-4965-8e6b-059a81882d12.png">

## 배경

게임을 만들고 싶은 사람과 웹 개발하고 싶은 사람들의 니즈가 서로 맞아 웹 기반 게임을 개발하게 되었습니다. 어느 장르의 게임을 만들까 고민하다가 슈팅 게임을 좋아하는 조원들의 의견과 검색 중 우연히 보게 된 우주 배경 서바이벌 게임을 보고 영감을 받아 이 게임을 기획하게 되었습니다. 

## 역할 분담

### Client

- 김효성
- 임송재

### Server

- 박청조
- 박현호

### Game

- 안호빈

### Design

- 한진선 (시각정보디자인학과 19학번)

## 기술 스택

### Common

- NX: monorepo 관리 툴

### Client & Game

- Node.js
- Typescript
- React
- Framer
- Phaser: Game Engine

### Server

- Spring boot JPA
- QueryDSL
- H2 Hibernate (Local ver.)
- Postman
- AWS
  - AWS EC2
  - AWS S3
  - AWS RDS

## 화면 구성

### 시작

- 회원가입
- 로그인
- 동적 배경화면

### 로비

- 접속자 목록
- 공개 채팅방
- 내 정보 (전적, 기체 선택)
- 빠른 시작
- 방 만들기
- 방 리스트
- 도움말
- 환경설정

### 대기방

공통

- 다른 유저 정보
- 나가기 버튼

방장

- 시작 버튼

유저

- 준비 버튼

### 인게임

- 구상중

![IMG_1293 (1)](https://user-images.githubusercontent.com/12953393/191632389-7870e37f-6efa-46c0-bada-05f195737753.jpeg)

## Extra

- Notion
- [Figma](https://www.figma.com/file/99F0HNcgFu5OQrcb8nZbKX/TopGun?node-id=0%3A1)
- Gather
