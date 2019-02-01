**在脚本同目录创建jtl和ResultReport文件夹，执行脚本会批量将jtl文件夹下的报告文件转换为html报告并放入ResultReport文件夹**

**linux（centos）脚本：**
----

----

**windows脚本：**
```
@echo off
@set h=%time:~0,2%
@set h=%h: =0%
@set file=%date:~0,4%%date:~5,2%%date:~8,2%%h%%time:~3,2%%time:~6,2%
@md %CD%\ResultReport\%file%
@cd %CD%\bin\
@echo ------------------ jtl list ------------------
for /R "..\jtl" %%s in (*) do (
        @echo  %%~ns.jtl
)
@echo ------------------ jtl list ------------------
@echo ------------------ All Begin ------------------
for /R "..\jtl" %%s in (*) do (
        @call jmeter -g %%s -o ..\ResultReport\%file%\%%~ns
        @echo  %%~ns.jtl end 
)
@cd ..
@echo ------------------- All End -------------------
@pause
```
