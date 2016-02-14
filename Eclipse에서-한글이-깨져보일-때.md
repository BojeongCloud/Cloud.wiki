소스코드를 작성하다보면 한글로 주석을 작성해야하는 때가 있습니다.
이클립스는 한글이 있는 파일을 유니코드(UTF-8) 형식으로 저장을 하는데,
간혹 다른 컴퓨터에서 저장한 파일을 읽을 때, 한글이 깨지는 현상을 

## .c 파일의 한글 깨짐현상 해결
Edit > Set Encoding > Other: UTF-8  
![Text Encoding Open Setting](https://github.com/Manicarus/BJCloud/blob/master/Images/Wiki/Encoding/Text_Encoding_Edit.png)  
![Text Encoding Set UTF-8](https://github.com/Manicarus/BJCloud/blob/master/Images/Wiki/Encoding/Text_Encoding_Setting.png)

## 콘솔의 한글 깨짐현상 해결
Run > Run Configuration > 프로젝트 이름의 실행파일 선택 > Common 탭 선택 > Encoding > Other: UTF-8  
![Console Encoding](https://github.com/Manicarus/BJCloud/blob/master/Images/Wiki/Encoding/Console_Encoding.jpg)