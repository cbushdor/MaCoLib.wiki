<!-- ------------------------------------------------------
* Created By : sdo
* File Name : Home.md
* Creation Date :2024-02-17 02:00:35
* Last Modified : 2024-02-17 02:00:45
* Email Address : cbushdor@laposte.net
* Version : 0.0.0.2
* License : 
* 	Permission is granted to copy, distribute, and/or modify this document under the terms of the Creative Commons Attribution-NonCommercial 3.0
* 	Unported License, which is available at http://creativecommons.org/licenses/by-nc/3.0/.
* Purpose :
------------------------------------------------------ -->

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
