## 컴퓨터알고리즘 자판기 제작 팀프로젝트 


1. Interface 구현
- JFrame, JLabel, JButton, ImageIcon, JTextfield, JOptionPane 등을 사용하여 사용자 인터페이스 구현
- 사진넣는데 애 먹었음.. ImageIcon -> Image -> ImageIcon 으로 변경변경해서 크기 줄였음 -> imageSetSize 메소드 구현

2. Event 구현
- -/+ 버튼 클릭
* JTextfield인 total_out에 총액 표시해주기
* 수량이 0일때 (-)버튼을 누르면 setEnabled false로 바꿔주기
- 계산 버튼 클릭
* 입력한 금액이 계산해야할 총액보다 작을 시 잔액부족 팝업 띄워주기
* 그게 아니면 그리디 알고리즘으로 거스름돈 거슬러줌
