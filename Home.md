Welcome to the jjenv wiki! - side-by-side execution environment for Windows.

# Overview

Idea is very symple, there exist very excellent project such as rbenv, pyenv, nvm, gvm, ..., why not merge into single simple shim based execution?

If shim can provide language specific environment variable, it would be easy to use for end-developers.

For example, 
* Powershell need `POWERSHELL_UPDATECHECK=Off`
* poetry requires `POETRY_HOME`
* ...


## Directory concepts:

~~~
c:\opt\
    `-+ jjenv.github\
      `-+ shims\                    # main path, user should add in path
      '-+ python.exe , pwsh.exe, go.exe, ruby.exe, bundler.exe, poetry.exe ..
      `-+ run\
        '- pyenv.ps1
        '- goenv.ps1
        '- rbenv.ps1
        '- nvm.ps1
        '- pwshenv.ps1
        '- jjenv.ps1
      `-+ lib\
      `-+ libexec\
        '- pyenv-install.ps1
        '- jjenv-install.ps1
        '- rbenv-install.ps1
        '- pyenv-shims.ps1
        '- goenv-shims.ps1
      '-+ specs\
        '- 
      '-+ plugins\
      '-+ externals\
                             
      '-+ python\
        '-+ versions\
          '-+ 3.8.7\
            '-+ build\
            '-+ tools\
              '- python.exe       
              '-+ Tools\
                '-+ ...
      '-+ ruby\
        '-+ versions\
          '-+ 3.8.7\
              '-+ ...

      '-+ PowerShell\
        '-+ versions\
         '-+ 7.1.2\
              '-+ ...
      '-+ golang\
        '-+ versions\
          '-+ 1.16\
              '-+ ...
~~~



# Thanks to

When I was wondering how to get python without install, I found [Scoop](https://scoop.sh/) project, which helped me with ease.
Also, nvm-windows, rbenv, pyenv, ... also, Microsoft start to make Powershell in side-by-side install with zip based package.

 