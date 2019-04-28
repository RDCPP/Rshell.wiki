# 환경변수/alias

* 원래 계획
    + key - value 형식으로 동적할당하여 char **에 넣어둔다.
    + 들어간 칸을 valid int 배열로 확인.
    + 비어있는 칸 중에서 가장 작은 값에 넣어둔다.

* 구현의 난항
    + 가장 시간 오래 잡아먹은 부분 중 하나
    + 할당까지는 어떻게 하겠는데, export/alias를 받아서 변환하는 법에서 막힘
    + $로 기존의 환경변수들은 받아지는데, 새롭게 만든 변수들은 system을 써도 불러와지지 않음.
    + alias의 경우 ll = ls -alF 인데, 이는 두개의 args로 쪼개야 하는데, 이를 쪼개 다시 *args[]에 재할당 하는 방법에서 막힘.
    + 이는 추후에 재설정할 목표로 두었음.

![ea1](https://github.com/RDCPP/Rshell/blob/master/wiki%20img/ea1.png)
![ea2](https://github.com/RDCPP/Rshell/blob/master/wiki%20img/ea2.png)