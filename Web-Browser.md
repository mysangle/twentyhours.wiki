## Web Browser

### 1. 기본적인 웹 브라우져 구현에 대해 공부해 볼 수 있는 Web Browser Engineering 이라는 책을 읽는다.

* [Web Browser Engineering](https://browser.engineering/index.html)
  * 파이썬으로 웹 브라우져를 만들어보는 책

### 2. 웹 브라우져의 UI를 WebGPU로 구현하기 위해 다음의 내용을 공부한다.

* [Learn Wgpu](https://sotrh.github.io/learn-wgpu/#what-is-wgpu)
  * WebGPU의 rust 구현인 wgpu 사용법을 설명한다.
* [WebGPU Unleashed: A Practical Tutorial](https://shi-yan.github.io/webgpuunleashed/)
  * WebGPU의 일반적인 내용에 대한 설명 문서
  * WebGPU를 지원하는 웹 브라우져에서 확인해가면서 공부해 볼 수 있다.

## Garbage Collection

* [ ] [The Garbage Collection Handbook](https://gchandbook.org/)(book)
* [ ] [A Unified Theory of Garbage Collection](https://courses.cs.washington.edu/courses/cse590p/05au/p50-bacon.pdf)(pdf)
* [ ] [Biased reference counting: minimizing atomic operations in garbage collection](https://dl.acm.org/doi/10.1145/3243176.3243195)(pdf)
* [ ] [Garbage Collection for Rust: The Finalizer Frontier](https://soft-dev.org/pubs/html/hughes_tratt__garbage_collection_for_rust_the_finalizer_frontier/)
* [ ] [Designing a GC in Rust](https://manishearth.github.io/blog/2015/09/01/designing-a-gc-in-rust/)
* [ ] [GC and Rust Part 0: Garbage Collection Background](https://blog.pnkfx.org/blog/2015/10/27/gc-and-rust-part-0-how-does-gc-work/)
* [ ] [A Tour of Safe Tracing GC Designs in Rust](https://manishearth.github.io/blog/2021/04/05/a-tour-of-safe-tracing-gc-designs-in-rust/)
* [ ] [GC Support in Rust: API Design](https://manishearth.github.io/blog/2016/08/18/gc-support-in-rust-api-design/)
* [ ] [Shifgrethor I: Garbage collection as a Rust library](https://without.boats/blog/shifgrethor-i/)
* [ ] [Piccolo - A Stackless Lua Interpreter](https://kyju.org/blog/piccolo-a-stackless-lua-interpreter/)
* [ ] [I built a garbage collector for a language that doesn't need one](https://claytonwramsey.com/blog/dumpster/)
* [ ] [Understanding Garbage Collection in JavaScriptCore From Scratch](https://webkit.org/blog/12967/understanding-gc-in-jsc-from-scratch/)
* [ ] [JavaScript: Servo’s only garbage collector](https://research.mozilla.org/2014/08/26/javascript-servos-only-garbage-collector/)
* [ ] [Land ahoy: leaving the Sea of Nodes](https://v8.dev/blog/leaving-the-sea-of-nodes)
* [ ] [Guide to Nova's garbage collector](https://trynova.dev/blog/guide-to-nova-gc)
* [x] [a simple semi-space collector](https://wingolog.org/archives/2022/12/10/a-simple-semi-space-collector)
* [ ] [A Guide to the Go Garbage Collector](https://go.dev/doc/gc-guide)

## 참고할 만한 글

* [x] [Rendering NG](https://developer.chrome.com/docs/chromium/renderingng)
* [x] [렌더링 성능 개선(1) — 렌더링 과정 이해하기](https://so-so.dev/web/browser-rendering-process/)
* [ ] [V8과 WebAssembly: 현대 자바스크립트 엔진의 구조와 성능 최적화](https://www.zigae.com/chrome-gc/)
* [ ] [Internals of Nova Part 1 - Sugar, spice, and everything nice...](https://trynova.dev/blog/internals-of-nova-part-1)
* [ ] [Better typography with text-wrap pretty](https://webkit.org/blog/16547/better-typography-with-text-wrap-pretty/)
  * https://news.hada.io/topic?id=20237
* [x] [A Python Interpreter Written in Python](https://aosabook.org/en/500L/a-python-interpreter-written-in-python.html)
* [x] [Recursive descent parsing에 대한 설명](https://eli.thegreenplace.net/tag/recursive-descent-parsing)
  * [x] [Recursive descent, LL and predictive parsers](https://eli.thegreenplace.net/2008/09/26/recursive-descent-ll-and-predictive-parsers)
  * [x] [Some problems of recursive descent parsers](https://eli.thegreenplace.net/2009/03/14/some-problems-of-recursive-descent-parsers)
  * [x] [A recursive descent parser with an infix expression evaluator](https://eli.thegreenplace.net/2009/03/20/a-recursive-descent-parser-with-an-infix-expression-evaluator)
  * [x] [Top-Down operator precedence (Pratt) parsing](https://eli.thegreenplace.net/2010/01/02/top-down-operator-precedence-parsing)
  * [x] [Parsing expressions by precedence climbing](https://eli.thegreenplace.net/2012/08/02/parsing-expressions-by-precedence-climbing)
* [x] [Parsing Expressions by Recursive Descent](https://www.engr.mun.ca/~theo/Misc/exp_parsing.htm)
* [ ] [Simple but Powerful Pratt Parsing](https://matklad.github.io/2020/04/13/simple-but-powerful-pratt-parsing.html)
* [ ] [Implementing Regular Expressions](https://swtch.com/~rsc/regexp/)
  * [x] [Regular Expression Matching: the Virtual Machine Approach](https://swtch.com/~rsc/regexp/regexp2.html)
* [x] [후속문(Continuation) : 제1부. 개념과 call/cc](https://guruma.github.io/posts/2018-11-18-Continuation-Concept/)
* [ ] [Arena allocator tips and tricks](https://nullprogram.com/blog/2023/09/27/)
* [ ] [프로그래밍 언어에 대한 내 생각을 바꾼 글들](https://news.hada.io/topic?id=20913)
* [ ] [Coroutines codegen](https://github.com/JetBrains/kotlin/blob/master/compiler/backend/src/org/jetbrains/kotlin/codegen/coroutines/coroutines-codegen.md)
* [ ] [코루틴 공식 가이드 읽고 분석하기](https://myungpyo.medium.com/reading-coroutine-official-guide-thoroughly-part-0-20176d431e9d)
* [x] [Inside a super fast CSS engine: Quantum CSS (aka Stylo)](https://hacks.mozilla.org/2017/08/inside-a-super-fast-css-engine-quantum-css-aka-stylo/)

## 참고 영상

* [LadyBird](https://github.com/LadybirdBrowser/ladybird)를 만들고 있는 Andreas Kling이 브라우져 개발 과정을 보여주는 유튜브 영상
  * https://www.youtube.com/playlist?list=PLMOpZvQB55be0Nfytz9q2KC_drvoKtkpS

## 참고를 위한 오픈 소스

* Gosub-engine 
  * rust로 구현한 Browser engine
  * https://github.com/gosub-io/gosub-engine
* Vello
  * 2D graphics rendering engine in rust
  * https://github.com/linebender/vello
* Retina
  * rust로 구현한 간단한 초기 버전
  * https://github.com/usadson/retina
* Boa
  * an embeddable and experimental Javascript engine written in Rust
  * https://github.com/boa-dev/boa
* Nova
  * a JavaScript and WebAssembly engine written in Rust
  * https://github.com/trynova/nova
* [awesome-browser](https://github.com/ZeroX-DG/awesome-browser?tab=readme-ov-file)
