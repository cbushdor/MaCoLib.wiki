<!-- ------------------------------------------------------
* Created By : sdo
* File Name : Home.md
* Creation Date :2024-02-17 02:00:35
* Last Modified : 2024-02-17 04:04:38
* Email Address : :q
* Version : 0.0.0.34
* License : 
* 	Permission is granted to copy, distribute, and/or modify this document under the terms of the Creative Commons Attribution-NonCommercial 3.0
* 	Unported License, which is available at http://creativecommons.org/licenses/by-nc/3.0/.
* Purpose :
    ------------------------------------------------------ -->


Welcome to the MaCoLib wiki!


Example below not fully covered watchout!
We use MyNewVimPlugin in our example.

==============================================================================

EXAMPLES

In $MYVIMRC

```
call plug#begin('~/.vim/plugged')

    " -------------------------------------------------------------------------------
    " We put on line our Library that manage the Color Library and other stuff
    Plug 'cbushdor/MaCoLib'

    " We call our plugin that call functions declraed in our library MaCoLib
    Plug 'cbushdor/MyHeadersFill_file'
    " -------------------------------------------------------------------------------

call plug#end()
```

in ~/.vim/plugged/MyHeadersFill_file/plugin/MyNewVimPlugin.vim

```
" We call function MyStartErrorMyHeadersFill_file() when BufNewFile, or BufRead
autocmd BufNewFile,BufRead * execute ":call MyStartErrorMyHeadersFill_file()"

" We put on line all variables from here

function! MyStartErrorMyHeadersFill_file(...)
    let MyArray = [
        \ [
        \   "Hello one ",
        \   ':hi MyColor  term=bold ctermfg=Blue guifg=#80a0ff gui=bold'
        \ ] ,
        \ [
        \   "Hello two ",
        \   ':hi MyColor  term=bold ctermfg=Cyan guifg=#80a0ff gui=bold'
        \ ]
        \]

    call AddToPrintColorString(MyArray, "Howdy my test are here ", ':hi MyColor  term=bold ctermfg=Red guifg=#80a0ff gui=bold')
    call PrintsColoredString(MyArray)
endfunction
```
