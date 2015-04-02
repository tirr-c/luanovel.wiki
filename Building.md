빌드하기
===

Windows
---

1.  Visual Studio 2013을 준비합니다. 없으신 분은 무료로 쓸 수 있는 [커뮤니티 버전](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)을 설치하세요.  
    물론 MinGW나 Cygwin을 쓰고 싶으신 분은 그래도 되지만, 빌드 구성은 되어 있지 않습니다. 나중엔 MinGW로 컴파일할 수 있도록 수정할 계획입니다.
2.  [GTK+](http://www.gtk.org/download/win32.php) **3.x**를 준비합니다. All-in-one bundle을 받고 압축을 풀어 주세요.
3.  `luanovel` 프로젝트의 디렉터리 설정에서, **포함 디렉터리**를 GTK+의 위치에 따라 변경합니다. `(GTKPATH)`는 GTK+의 `bin` 디렉터리 등이 있는 경로입니다.
    
    ```
(GTKPATH)/include
(GTKPATH)/include/pango-1.0
(GTKPATH)/include/glib-2.0
(GTKPATH)/lib/glib-2.0/include
(GTKPATH)/include/cairo
(GTKPATH)/include/freetype2
    ```
4.  **라이브러리 디렉터리**는 다음과 같이 변경합니다.
    
    ```
(GTKPATH)/lib
    ```
5.  빌드를 해 봅니다. 만약 실패했다면 [이슈를 남겨 주세요](https://github.com/VBChunguk/luanovel/issues).