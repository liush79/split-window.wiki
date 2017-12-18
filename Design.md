### Start
* 같은폴더에 split_window.cfg 파일이 없으면 처음 사용자라고 판단.
  * 처음 사용자면.. 간단히 설명을 보여준다? <-- 일단은 빼자.

### Tray menu
* 프로그램 시작하면 트레이 아이콘만 뜬다.
  * 트레이 아이콘에서 오른쪽 클릭하면 메뉴를 보여준다.
    * [[misc/wiki-image/traymenu.jpg]]
    * ![traymenu](https://github.com/liush79/split-window/tree/master/misc/wiki-image/traymenu.jpg)
  * When push Ctrl 은 컨트롤을 누른상태로 드래그했을때 어떤 모양으로 창을 배치할지 선택한다는 의미이다.
  * 나머지 메뉴들도 같은 의미, Ctrl, Alt, Ctrl+Alt의 총 3가지 화면 배치를 이용할 수 있다. 
  * Settings... 는 아직 생각중.. 디테일 설정..같은거 하면 좋을거같음.

### Main window
* 트레이 메뉴에서 When push ctrl을 선택하면 아래와 같은 화면이 나온다. 
  * ![mainwindow](https://github.com/liush79/split-window/tree/master/misc/wiki-image/mainwindow.jpg)
  * 처음 시작하면 윈도우 바탕화면을 모두 반투명 하게 가리는 윈도우가 생기게 되고 중앙에 수직/수평 버튼이 있게 된다.
  * 이 버튼을 누르면 수직 또는 수평으로 나뉘게 되어 영역을 설정할 수 있도록 한다.

### Control window
* Main window 왼쪽 상단에는 AlwaysTop 속성을 가진 control 윈도우가 나타난다. 
  * size control 버튼: 이 버튼을 누르면 전체화면으로 있던 main window가 적당한 크기로 작아지면서 윈도우 사이즈를 조절할 수 있게 된다. 
  * save 버튼: 이 버튼을 누르면 현재 모든 설정을 cfg 파일에 저장하고 모든 윈도우가 사라진다. 
    * cfg파일은 첫문자가 # 이면 comment로 인식.. 또한 comment는 키워드로도 활용
    * split_window.cfg sample
` # CTRL
# coordinate
0,0,840,1050
841,0,839,525
841,516,839,524
# ALT
# coordinate
0,0,840,1050
`

### Usage
* 화면을 적당히 아래처럼 분리한 후 저장했다고 하면 
  * ![splitwindow](https://github.com/liush79/split-window/tree/master/misc/wiki-image/splitwindow.jpg)
* 익스플로러를 띄우고 컨트롤을 누른 상태로 3 번 영역으로 드래그 한 경우 아래 그림처럼 3번 영역에 익스플로러가 위치하게된다.
  * ![splitwindow2](https://github.com/liush79/split-window/tree/master/misc/wiki-image/splitwindow2.jpg)