Welcome to the MaCoLib wiki!

==============================================================================
EXAMPLES                                                  help_MaCoLib_Example

```
    " We put on line all variables from here
execute "source  "..expand('<sfile>:p:h').."/../../MaCoLib/pluggin/MaCoLib.vim"

  let MyArray = [
             [
                   "Hello one ",
                 ':hi MyColor  term=bold ctermfg=Blue guifg=#80a0ff gui=bold'
                         ],
             [
                           "Hello two ",
                                 ':hi MyColor  term=bold ctermfg=Cyan guifg=#80a0ff gui=bold'
                         ]
        ]
  call AddToPrintColorString(MyArray,
                      "Howdy my test are here ",
                                                                ':hi MyColor  term=bold ctermfg=Red guifg=#80a0ff gui=bold')
  call PrintsColoredString(MyArray)
  echo ""
  call ClearStringColor(MyArray)
  echo ""
  call PrintsColoredString(MyArray)
  echo ""
  call AddHeadStringColor(MyArray,
               [
                                  "1 New Howdy my test are here ",
                                        ':hi MyColor  term=bold ctermfg=Red guifg=#80a0ff gui=bold'
                                 ]
                                )
  call PrintsColoredString(MyArray)
  echo ""
  echo ""
  call AddStackStringColor(MyArray,["23 New Howdy my test are here ",':hi MyColor  term=bold ctermfg=Green guifg=#80a0ff gui=bold'])
  call PrintsColoredString(MyArray)
  echo ""
  echo ""
  echohl WarningMsg
  let a = input(" 2 new tests:")
  echohl None
```
