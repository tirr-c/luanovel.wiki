luanovel Conversation Script
===

아래에 있는 스크립트는 컨셉트입니다. 아직 문법 규정은 정해지지 않았습니다.

`my_script.lcs`:

    !default-language ko-KR
    :SomeLabel
    @unnamed_character some illust name:
    무엇부터 하시겠어요? 식사, 아니면 목욕?\
    * .dinner 식사\
    * .bath 목욕\
    * .wtf 너\
    
    .dinner
    ! luanovel.status.selected_item = 0
    @
    {luanovel.character.unnamed_character.name}이 식사를 준비한다.\
    !jump SomeOtherLabel
    
    .bath
    ! luanovel.status.selected_item = 1
    @
    {luanovel.character.unnamed_character.name}이 욕조에 물을 받는다.\
    !jump SomeOtherLabel
    
    .wtf
    ! luanovel.status.selected_item = 2
    @
    여기에는 뭐라고 적어야 할지 모르겠다.\
    
    :SomeOtherLabel
    ! my_lua_function(luanovel.status.selected_item)
    @another_character some illust name:
    (어쩌고저쩌고)\

`my_script.lua`:
```Lua
my_lua_function = function (item)
  if (item == 2) luanovel.system.message("wtf?!")
end
```

스크립트를 이렇게 짜고 나면, luanovel 컴파일러는 각각의 스크립트를 바이트코드로 컴파일하기 시작합니다. Lua 스크립트는 luac를 사용해 컴파일합니다.

`0.lcsa` (중간 생성 코드):

    :SomeLabel
    selcrt "unnamed_character"
    show "some illust name"
    clear buffer
    append lit. ko-KR\"무엇부터 하시겠어요? 식사, 아니면 목욕?"
    present
    wait input
    
    opt init 3
    opt .dinner ko-KR\"식사"
    opt .bath ko-KR\"목욕"
    opt .wtf ko-KR\"너"
    opt present
    opt wait input
    
    .dinner
    exec "luanovel.status.selected_item = 0"
    selcrt nil
    clear buffer
    append var. "luanovel.character.unnamed_character.name"
    append lit. ko-KR\"이 식사를 준비한다."
    present
    wait input
    jump SomeOtherLabel
    
    .bath
    exec "luanovel.status.selected_item = 1"
    selcrt nil
    clear buffer
    append var. "luanovel.character.unnamed_character.name"
    append lit. ko-KR\"이 욕조에 물을 받는다."
    present
    wait input
    jump SomeOtherLabel
    
    .wtf
    exec "luanovel.status.selected_item = 2"
    selcrt nil
    clear buffer
    append lit. ko-KR\"여기에는 뭐라고 적어야 할지 모르겠다."
    present
    wait input
    
    :SomeOtherLabel
    exec "my_lua_function(luanovel.status.selected_item)"
    selcrt "another_character"
    show "some illust name"
    clear buffer
    append lit. ko-KR\"(어쩌고저쩌고)"
    present
    wait input

이 중간 생성 코드의 각 문자열은 로캐일끼리 묶여 하나의 리소스 파일로 출력되고, 문자열 위치에는 문자열을 가리키는 포인터만이 남게 됩니다.