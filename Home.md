<!-- ------------------------------------------------------
* Created By : sdo
* File Name : Home.md
* Creation Date :2024-02-17 02:00:35
* Last Modified : 2024-04-24 00:39:24
* Email Address : cbushdor@laposte.net
* Version : 0.0.0.81
* License : 
* 	Permission is granted to copy, distribute, and/or modify this document under the terms of the Creative Commons Attribution-NonCommercial 3.0
* 	Unported License, which is available at http://creativecommons.org/licenses/by-nc/3.0/.
* Purpose :
    ------------------------------------------------------ -->


Welcome to the MaCoLib wiki!


Example below not fully covered watchout!
We use [MyNewPlugin](https://github.com/cbushdor/MyNewPlugin) in our example to check that our library is online!

FOLLOW THIS OTHER EXAMPLE (**_for the one who are in a hurry_**)!

In $MYVIMRC you should have something like this.

```
call plug#begin('~/.vim/plugged')

    " -------------------------------------------------------------------------------
    " We put on line our library that MAnage the COlor LIBrary and other stuff
    Plug 'cbushdor/MaCoLib'


    " Add this line for tests purpose
    " The following line will let vim know that you have a plugin locally
    " follow next instructions to create it locally!
    Plug 'cbushdor/MyNewPlugin'
    " -------------------------------------------------------------------------------

call plug#end()
```

Create *~/.vim/plugged/MyNewPlugin/plugin/* directories:

```
cd ~/.vim/plugged/
mkdir -p MyNewPlugin/plugin/
cd MyNewPlugin/plugin/
```

Create *MyNewVimPlugin.vim* file in **~/.vim/plugged/MyNewPlugin/plugin/**:


```
" We call function TryColors() when BufNewFile.
autocmd BufNewFile * execute ":call TryColors()"

function! TryColors(...)
    try
        " Read when in vim 
        " :help :highlight
        let l:obj = MaCoLib#new(
                    \           [
                    \               ["Another test",":hi comment ctermfg=grey ctermbg=darkblue",g:MACOLIB_PRINT],
                    \               ["\nHello everybody Brown\n", ':hi MyColor  term=underline ctermfg=Brown guifg=#80a0ff',g:MACOLIB_PRINT],
                    \               ["Hello everybody DarkGrey\n", ':hi MyNewColor  term=italic ctermfg=DarkGrey guifg=#80a0ff gui=bold',g:MACOLIB_PRINT],
                    \               ["Hello everybody Gray", ':hi MyAddedColor  term=italic ctermfg=Gray guifg=#80a0ff gui=bold',g:MACOLIB_PRINT],
                    \               ["Hello everybody LightBlue", ':hi MyColor  term=italic ctermfg=LightBlue guifg=#80a0ff gui=bold',g:MACOLIB_PROMPT],
                    \               ["Hello everybody Blue", ':hi MyColor  term=italic ctermfg=Blue guifg=#80a0ff gui=bold',g:MACOLIB_PRINT],
                    \               ["HeLLo everybody DarkBlue", ':hi MyColor  term=italic ctermfg=DarkBlue guifg=#80a0ff gui=bold',g:MACOLIB_PROMPT],
                    \               ["HeLLo everybody another prompt Red", ':hi MyColor  term=italic ctermfg=Red guifg=#80a0ff gui=bold',g:MACOLIB_PROMPT ],
                    \               ["HeLLo everybody another prompt DarkRed", ':hi MyColor  term=italic ctermfg=DarkRed guifg=#80a0ff gui=bold',g:MACOLIB_PROMPT ],
                    \               ["Hello everybody DarkYellow", ':highlight MyColor ctermfg=darkgreen guifg=darkgreen',g:MACOLIB_PRINT]
                    \           ],
                    \)
        let MyArray = [
                    \ [
                    \   "Hello four " ,
                    \   ':hi MyColor  term=italic ctermfg=Yellow guifg=#80a0ff gui=bold'
                    \ ] ,
                    \ [
                    \   "Hello five ",
                    \   ':hi MyColor  term=bold ctermfg=Cyan guifg=#80a0ff gui=bold'
                    \ ]
                    \]

        call l:obj.addToPrintColorString("Hello six object",
                    \ ':hi MyColor  term=bold ctermfg=Red guifg=#80a0ff gui=bold',
                    \ g:MACOLIB_PRINT)
        call l:obj.addToPrintColorString("Hello seven object",
                    \ ':hi MyColor  term=bold ctermfg=Red guifg=#80a0ff gui=bold',
                    \ g:MACOLIB_PROMPT)
        echo l:obj.prints_and_prompts()
    catch
    finally
        if l:obj.clearStringColor()
            echo "We cleaned our stack\n"
        else
            echo "Not cleaned"
        endif
    endtry
endfunction
```

If you open a file in ~/Downloads s.a:

```
cd ~/Downloads
vi file.txt
```

you should have something on the screen!
