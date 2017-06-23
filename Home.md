Welcome to the seilingAvoid wiki!

1. 역사

- 17.06.23 : 첫 번째 버젼이 업로드 되었습니다.


2. 구조

- 매인메뉴 : loadMenu() 함수가 메인 메뉴를 프린트하고 main()의 while loop에서 사용자의 키입력을 기다립니다 .

- 게임 : 
  gameSTART()의 while loop내에서 게임이 진행됩니다. 한 사이클이 지날때마다 캐릭터가 움직이고, 천장이 내려옵니다. 
  천장과 캐릭터가 Hit하면 loop를 빠져나오는 방식입니다. 
  일정 Score이상이 넘으면 level이 바뀌고, 게임이 빨라집니다.
  
- Player Print :
  player의 X좌표에 Player의 위치 '◎'를 print하고,나머지 위치는 공백' '을 print 합니다
  화면을 벗어난 입력은 되지않도록 처리합니다.

- Ceiling Print :
  Ceiling의 hole값에 해당하는 위치는 공백' '을 print하고 나머지 위치는 '■'을 print합니다.
  Ceiling의 wait값이 있으면 print하지 않습니다. 그리고 Ceiling의 y값을 1 낮춥니다.

- Hit test :
  Ceiling이 바닥에 도달했을때, Player가 Hole위치에 있는지 아닌지를 check합니다. 

- ceiling reset :
  Ceiling이 바닥에 도달하면 hole1값이 랜덤으로 리셋되고, 다시 위에서 부터 떨어집니다.
  wait time은 level에 따라 달라집니다.

- 결과 출력:
  player의 이름을 입력받아 결과를 record.txt 파일로 출력합니다.
  게임 기록은 저장되어 계속 확인할 수 있습니다.