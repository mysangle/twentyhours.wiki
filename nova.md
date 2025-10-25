# [Nova](https://github.com/trynova/nova)

# [Crafting Interpreters](https://craftinginterpreters.com/)

* 실행을 위한 바이트 코드를 순서대로 메모리에 저장한다. 
* 상수를 위해 별도의 constant pool을 둔다.
  * bytecode 뒤에 상수의 인덱스를 둔다.
  * 바이트코드 해석시 인덱스를 통해 상수의 값을 찾는다.
  * 예를 들어 바이트 코드가 'OP_CONSTANT 0' 이라면 상수 풀의 인덱스 0인 곳에서 값을 가져온다.
* line number 저장
  * 바이트 코드와 같은 크기의 메모리를 할당
  * 바이트 코드와 같은 위치에 line number를 저장
  * 에러가 나거나 디버그용으로 사용
* VM은 바이트 코드를 순서대로 하나하나씩 실행한다.
  * switch 문의 개선: [Faster interpreters in Go: Catching up with C++](https://planetscale.com/blog/faster-interpreters-in-go-catching-up-with-cpp)

