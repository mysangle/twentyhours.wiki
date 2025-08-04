## CRDT

### 1. CRDT가 무었인지 살펴본다.

* [An introduction to state-based CRDTs](https://www.bartoszsypytkowski.com/the-state-of-a-state-based-crdts/)
* [cola](https://github.com/nomad/cola)를 구현한 개발자가 적은 블로그 글을 살펴본다.
  * 앞부분에 기본적인 CRDT에 대한 설명이 있고, 뒷 부분에 cola의 구현에 대한 내용이 있다.
  * [cola: a text CRDT for real-time collaborative editing](https://nomad.foo/blog/cola)
* [Matthew Weidner](https://mattweidner.com/)의 시리즈 글을 읽어본다.(총 4부분으로 되어 있다.)
  * [CRDT Survey](https://mattweidner.com/2023/09/26/crdt-survey-1.html)

### 2. Joseph Gentle의 CRDT 간단하게 구현해보는 유투브를 살펴본다.

* [Text CRDTs from scratch, in code!](https://www.youtube.com/watch?v=_lQ2Q4Kzi1I&t=4s)

### 3. CRDT를 구현한 [Loro](https://github.com/loro-dev/loro)가 어떤 기능을 가지고 있는지 살펴본다.

* https://loro.dev/docs
* 애플리케이션과 Loro를 어떻게 연동하는지도 살펴보면 좋다.
  * https://github.com/loro-dev/loro-prosemirror

### 4. CRDT 구현에 관련된 논문을 살펴본다.

* [Peritext: A CRDT for Collaborative Rich Text Editing](https://dl.acm.org/doi/10.1145/3555644)
  * [Peritext: A CRDT for Rich-Text Collaboration](https://www.inkandswitch.com/peritext/)
* [Collaborative Text Editing with Eg-walker: Better, Faster, Smaller](https://arxiv.org/abs/2409.14252)
  * [Collaborative Text Editing with Eg-Walker](https://www.youtube.com/watch?v=rjbEG7COj7o&t=771s)
* [The Art of the Fugue: Minimizing Interleaving in Collaborative Text Editing](https://arxiv.org/abs/2305.00583)

## 참고할 글

* [Google Docs 같은 실시간 협업 에디터를 만드는 방법](https://hackerwins.github.io/2019-04-16/co-editor)
* [An Interactive Intro to CRDTs](https://jakelazaroff.com/words/an-interactive-intro-to-crdts/)
* [How CRDTs make multiplayer text editing part of Zed's DNA](https://zed.dev/blog/crdts)
* [Beelay - A new sync protocol for Automerge](https://github.com/automerge/beelay/blob/main/docs/protocol.md)
* [x] [5000x faster CRDTs: An Adventure in Optimization](https://josephg.com/blog/crdts-go-brrr/)

## 참고할 오픈 소스

* Loro
  * https://github.com/loro-dev/loro
* Yorkie
  * https://github.com/yorkie-team