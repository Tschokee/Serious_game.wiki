Játék definiálása 2 lépésben hajtható létre.

## Első lépés:

Hozz létre egy metódust, ami meghatározza a játék alapjait.

1. Hozzon létre egy `Game` osztályt. Pl.:
[InitOsztoka](https://github.com/Tschokee/Serious_game/blob/master/SeriousGameWPF/SeriousGameWPF/SeriousGameWPF/MainWindow.xaml.cs#L56)

2. Hozd létre és töltsd fel a GameMode-okat. Pl.:
[OsztokaGameModes]
(https://github.com/Tschokee/Serious_game/blob/master/SeriousGameWPF/SeriousGameWPF/SeriousGameWPF/MainWindow.xaml.cs#L67)

3. Add hozza az osztályt a MainMenuHandler-hez:Pl.:
[AddOsztoka]
(https://github.com/Tschokee/Serious_game/blob/master/SeriousGameWPF/SeriousGameWPF/SeriousGameWPF/MainWindow.xaml.cs#L70)


## Második lépés

A GenerateActiveContentForX metódus létrehozása: Pl.: [GenerateActiveContentforOsztoka](https://github.com/Tschokee/Serious_game/blob/master/SeriousGameWPF/SeriousGameWPF/SeriousGameWPF/MainWindow.xaml.cs#L113)

Itt a dől el az, hogy az adott játék melyik GameMode-ja indul el, tehát a GameMode paramétert figyelembe kell venni.

