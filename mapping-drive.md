`@ECHO OFF`

`ECHO Zweck: Mapping von D:\ auf virtuelles Laufwerk P:`

`subst P: "D:\"`

`rem Andere Möglichkeiten:`

`rem subst P: "D:\Projekte"`

`rem net use P: \\localhost\Projekte`
