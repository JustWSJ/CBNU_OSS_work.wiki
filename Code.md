들어갈 내용: 랜덤 이벤트 in DayN, 엔딩 조건?
# 게임 기능 호출 순서

## 게임 시작
게임 시작 화면에서..  
1. 새 게임    
- **SelectCharacter()**
  - **Story(튜토리얼)** → [참고: System\\캐릭터 설정] → **Combat(튜토리얼 전투)** → **Save()** → **StartDay(세이브)**   
    (day0 종료 및 day1 시작)   

2. 로드 게임  
- **StartDay(세이브)**  
---

StartDay함수에 의해 dayN시작  
## dayN 
캠프에서 시작  
1. MENU  
- **Menu()**  
  1) **ShowStatus()**  
  2) **OpenInventory()**  
2. 탐험  
- **Explore()** [탐험 부분으로..]
3. NPC와 상호작용 
- **NpcInteraction()** 
4. 휴식  
- **Save()** → 다음 날 시작


---

## 탐험
  

# 함수 사용처 / 기능 설명(ABC순)
Combat(): 전투 상황에서 호출 / 인수: (전투 상황명), 전투 상황에 돌입함.  

Menu(): 전투 상황 이외(캠프, 탐험) 중 호출 / Menu에서 선택 가능한 기능 표시와 선택. [참고: System\\메뉴 시스템]  

OpenInventory(): Menu에서 인벤토리 선택 시 호출 / 장비 중인 아이템과 인벤토리의 아이템을 표시하고, 아이템 선택하기(장착 or 사용됨) or 돌아가기 [참고: System\\메뉴 시스템]  

Save(): 진도 저장 시 호출(day넘어갈 때) / 데이터를 저장함.  

SelectCharacter(): 새 게임에서 호출 / 스토리->캐릭터 선택->전투->세이브 구성->1일차 넘어가기를 함.   

ShowStatus(): Menu에서 상태 표시 선택 시 호출 / [참고: System\\메뉴 시스템]  

StartDay(): dayN 시작 시 호출(Load 기능) / 인수: (세이브 파일), 세이브 파일의 데이터를 읽고 변수를 맞게 초기화 해준다. 그 후 dayN을 시작함.  

Story(): 스토리 출력 상황에 사용 / 인수: (해당 스토리 파일명), 파일에서 스토리 읽어 들여 출력하도록 함.  

