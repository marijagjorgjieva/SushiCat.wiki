Во Player класата се содржат сите променливи, објекти и методи кои се потребни за чување на корисникот на играта:
- **`playerName`**: име на корисник    *
- **`highscore `**: најдобар постигнат успех      *
- **`right`**: слика на мачка аватарот за десно
- **`left`**: слика на мачка аватарот за лево
- **`up `**: слика на мачка аватарот за горе
- **`down `**: слика на мачка аватарот за долу   
- **`playedGames `**: број на изиграни игри    *
- **`winnedGames`**: број на победени игри   * <br><br>
_Вредностите на променливите означени со * се чуваат во User Settings_
```c#
        public String playerName { get; set; }
        public int highscore { get; set; }
        public Image right { get; set; }
        public Image left { get; set; }
        public Image up { get; set; }
        public Image down { get; set; }
        public int playedGames {get; set;}
        public int winnedGames { get; set; }
        public Player()
        {
            playerName = (string)Settings.Default["PlayerName"];
            highscore = (int)Settings.Default["MaxScore"];
            playedGames = (int)Settings.Default["PlayedGames"];
            winnedGames = (int)Settings.Default["WinnedGames"];
            ChangeImages();
        }
```
## Методи
### `ChangeImages`
Промена на сликите `right`, `left`, `up`, `down` врз основа на `CatIndex` кој се чува во User Settings, a до негова промена може да дојде преку формата `Customize`.
```c#
        public void ChangeImages()
        {
            int index= (int)Settings.Default["CatIndex"];
            switch (index)
            {

                case 1:
                    right = Properties.Resources.Right;
                    left=Properties.Resources.Left;
                    up=Properties.Resources.Up; 
                    down=Properties.Resources.Down;
                    break;
                case 2:
                    right = Properties.Resources.GrayRight;
                    left = Properties.Resources.GrayLeft;
                    up = Properties.Resources.GrayUp;
                    down = Properties.Resources.GrayDown; 
                    break;
                case 3:
                    right = Properties.Resources.PinkRight;
                    left = Properties.Resources.PinkLeft;
                    up = Properties.Resources.PinkUp;
                    down = Properties.Resources.PinkDown;
                    break;
                case 4:
                    right = Properties.Resources.YellowRight;
                    left = Properties.Resources.YellowLeft;
                    up = Properties.Resources.YellowUp;
                    down = Properties.Resources.YellowDown;
                    break;

            }
        }
```
### `UpdateHighscore`
Доколку предадената вредност score na функцијата е најдобар резултат во играта (проверка со `IsHighscore`), тогаш вредноста се запишува како нов најдобар резултат во User Settings.
```c#
        public void UpdateHighscore(int score)
        {
            if(IsHighscore(score))
                highscore = score;
            Settings.Default["MaxScore"]=highscore;
            Settings.Default.Save();

        }
```
### `IsHighscore`
Функцијата враќа **true** доколку вредноста на score е најдобар резултат, а во спротива враќа **false**.
```c#
        public bool IsHighscore(int score)
        {
            if (highscore < score)
                return true;
            else return false;
        }
```
### `UpdatePlayed`
Со повик на функцијата `UpdatePlayed` се зголемува бројот на `playedGames` за едно и тој резултат повторно се запишува во User Settings. (1) Воедно, доколку бројот на изиграни игри го задоволува условот за нов Achievement во играта се отклучува нова боја на аватарот на мачката.
```c#
        public int UpdatePlayed()
        {
            bool pink = (bool)Settings.Default["PinkUnlocked"];
            playedGames++;
            Settings.Default["PlayedGames"] = playedGames;
            Settings.Default.Save();
            if (!pink && playedGames == 10) //(1)
            {
                Settings.Default["PinkUnlocked"] = true;
                Settings.Default.Save();
                return 1;
            }
           return 0;
        }
```
### `UpdateWinned`
Со повик на функцијата `UpdateWinned` се зголемува бројот на `winnedGames` за едно и тој резултат повторно се запишува во User Settings. (1) Воедно, доколку бројот на победени игри ги задоволува некој од условите за нов Achievement, се отклучува соодветната боја на аватар на мачката за тоа постигнување.
```c#
        public int UpdateWinned()
        {
            bool gray =(bool) Settings.Default["GrayUnlocked"];
            bool yellow = (bool)Settings.Default["YellowUnlocked"];
            winnedGames++;
            Settings.Default["WinnedGames"] = winnedGames;
            Settings.Default.Save();
            if (!gray&&winnedGames==1)
            {
                Settings.Default["GrayUnlocked"] = true;
                Settings.Default.Save();
                return 1;
            }
            if (!yellow && winnedGames == 5)
            {
                Settings.Default["YellowUnlocked"] = true;
                Settings.Default.Save();
                return 1;
            }
            return 0;
            
        }
```
