# pipeline backgroung redirection

* 목적
    + execvp 사용시, ls | grep D 와 같은 명령어를 쳐서 보내면 명령어들이 제대로 작동하지 않는다. >도 마찬가지.
    + background는 &로 bg에서 작동되도록 만든다.
    + 간단하게 사용할 수 잇을 정도로만 만든다.
* 구현 난항점
    + pipe() 함수를 써서 pipeline을 구현해야 하는데, 이 함수의 동작하는 방식을 다른 코드를 보고 따라해봐도 작동이 되지를 않았다.
    + redirection 또한 갖다 써봐도 잘 안 되었음.
    + 이 중 background만 그럴듯한 형태를 구축하고, 나머지는 일단 system으로 보내버렸음.
    + pipeline 공부를 하여 이를 제대로 작동시키는 것이 가장 최우선 목표.

![prb](https://github.com/RDCPP/Rshell/blob/master/wiki%20img/prb.png)