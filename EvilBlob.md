Во  **EvilBlob** класата се содржат сите променливи, објекти и методи кои се потребни за движење на EvilBlob карактерот:
* `BlobImage`: инстанца од класа PictureBox, претставува сликата која се поставува на `GameScreen`
* `timer`: со секое TimerTick карактерот се движи во насоката currentDirection, доколку таа акција е дозволена
* `hometimer`: се користи за придвижување на EvilBlob во насока на почетната позиција, се активира по колизија со играчот
* `waittimer`: се активира по пристигнување на почетната позиција (придвижено со `hometimer`)
* `xCoordinate`: променлива која означува Х координата на локацијата на карактерот кај матрицата на лавиринтот
* `yCoordinate`: променлива која означува Y координата на локацијата на карактерот кај матрицата на лавиринтот
* `currentDirection `: променлива која означува насоката на движење на карактерот
* `gameScreen`: инстанца од класа `GameScreen`, се користи за поставување на `BlobImage` на `GameScreen`
```c#
        public PictureBox BlobImage = new PictureBox();
        public Timer timer = new Timer();
        public Timer hometimer = new Timer();
        public Timer waittimer=new Timer();
        public int xCoordinate = 0;
        public int yCoordinate = 0;
        public int currentDirection = 0;
        private GameScreen gameScreen;

        public EvilBlob(GameScreen gameScreen)
        {
            timer.Interval = 350;
            timer.Enabled = true;
            timer.Tick += new EventHandler(MoveBlob);

            hometimer.Interval = 1;
            hometimer.Enabled = false;
            hometimer.Tick += new EventHandler(GoHome);

            waittimer.Interval = 3000;
            waittimer.Enabled = false;
            waittimer.Tick += new EventHandler(Wait);
            this.gameScreen = gameScreen;
        }
```
## Методи
### `SetImage`
Поставување на `BlobImage` и додавање на контролите на `gameScreen`.
```c#
        public void SetImage()
        { 
            BlobImage.Image = Properties.Resources.EvilBlob;
            currentDirection = 1;
            xCoordinate = 360 / 40;
            yCoordinate = 480 / 40;
            BlobImage.Location = new Point(360, 480);
            BlobImage.Size = new Size(40, 40);
            gameScreen.Controls.Add(BlobImage);
            BlobImage.Name = "BlobImage";
            BlobImage.SizeMode = PictureBoxSizeMode.StretchImage;
            BlobImage.BackColor = Color.Transparent;
            BlobImage.BringToFront();
        }
```
### `Wait`
Со повикување на `Wait`, се активира `timer`, а се деактивира `waittimer`.
```c#
        private void Wait(object sender, EventArgs e)
        {          
            timer.Enabled = true;
            waittimer.Enabled= false;
        }
```
### `GoHome`
`hometimer ` се активира по колизија на EvilBlob со мачката. Со секое Тick na `hometimer`се повикува методот `GoHome`. Со секое повикување на `GoHome` локацијата на `BlobImage` се придвижува поблизу до почетната позиција. (1) Доколку е достигната почетната позиција се променува вредноста на xCoordinate и yCoordinate, се деактивира `hometimer`, се активира `waittimer`. Исто така се овозможува повторно движење на мачката со  `gameScreen.cat.timer.Enabled = true;`.
```c#
        private void GoHome(object sender, EventArgs e)
        {
            int newX = BlobImage.Location.X;
            int newY = BlobImage.Location.Y;

            if (newX > 360) { newX -= 5;}
            else if (newX < 360) newX += 5;

            if (newY > 480) { newY -= 5;}
            else if (newY < 480) newY += 5;

            BlobImage.Location=new Point(newX, newY);
            if (BlobImage.Location.Y == 480 && BlobImage.Location.X == 360) // (1)
            {
                xCoordinate = 360/40;
                yCoordinate = 480/40;
                hometimer.Enabled = false;
                waittimer.Enabled = true;
                gameScreen.cat.timer.Enabled = true;
                gameScreen.maze.SetUpMaze();

            }
        }
```
### `MoveBlobInDirection`
Со повикување на методот `MoveBlobInDirection`, `BlobImage `се движи во насоката на параметарот direction, а воедно се променуваат и вредностите на променливите xCoordinate и yCoordinate. 
```c#
        public void MoveBlobInDirection(int direction)
        { 
            if (CheckDirection(direction))
            {
                currentDirection = direction;
                switch (direction)
                { 
                    case 1: BlobImage.Top -= 40; yCoordinate--; break;
                    case 2: BlobImage.Left += 40; xCoordinate++; break;
                    case 3: BlobImage.Top += 40; yCoordinate++; break;
                    case 4: BlobImage.Left -= 40; xCoordinate--; break;
                }
            }
        }
```
### `UpdateDirection`
Со повикување на методот `UpdateDirection`, се пресметуваат вредностите за оддалеченост на EvilBlob од мачката со повик на функцијата `GetDistance` и се сместуваат во соодветните променливи. Потоа се прави споредба за најблиското растојание, односно се наоѓа минимум помеѓу тие 4 вредности со функцијата `Compare` и добиената вредност се поставува како нова вредност на променливата `currentDirection` 
```c#
        public void UpdateDirection()
        {
            double distance1 = GetDistance(1);
            double distance2 = GetDistance(2);
            double distance3 = GetDistance(3);
            double distance4 = GetDistance(4);
            currentDirection = Compare(distance1, distance2, distance3, distance4);
        }
```
### `GetDistance`
Со повикување на методот `GetDistance`, се пресметуваат вредностите за оддалеченост на EvilBlob од мачката за параметарот direction. Се пресметува со повик на функцијата `Euclid`, која враќа евклидово растојание за оддалеченоста помеѓу EvilBlob и мачката доколку проверката `CheckDirection` враќа вредност true, а во спротива методот враќа int.MaxValue за проверка на насока која не е дозволена за движење.
```c#
         private double GetDistance(int direction)
        {
            switch (direction)
            {
                case 1:
                    if (CheckDirection(1)){
                        return Euclid(xCoordinate, yCoordinate - 1, gameScreen.cat.xCoordinate, gameScreen.cat.yCoordinate);
                    }
                    break;
                case 2:
                    if (CheckDirection(2))
                    {
                        return Euclid(xCoordinate + 1, yCoordinate, gameScreen.cat.xCoordinate, gameScreen.cat.yCoordinate);
                    }
                    break;
                case 3:
                    if (CheckDirection(3))
                    {
                        return Euclid(xCoordinate, yCoordinate + 1, gameScreen.cat.xCoordinate, gameScreen.cat.yCoordinate);
                    }
                    break;
                case 4:
                    if (CheckDirection(4))
                    {
                        return Euclid(xCoordinate - 1, yCoordinate, gameScreen.cat.xCoordinate, gameScreen.cat.yCoordinate);
                    }
                    break;
            }
            return int.MaxValue;
        }
```
### `Еuclid`
Враќа евклидово растојание за дадените вредности
```c#
        public double Euclid (int x,int y,int x1,int y1)
        {
            return Math.Sqrt(Math.Pow(x - x1, 2) + Math.Pow(y - y1, 2));
        }
```
### `MoveBlob`
EventHandler na `timer`.Tick. Со повикување на методот `MoveBlob`, `BlobImage `се повикуваат методите `UpdateDirection`, `MoveBlobInDirection`, а воедно се прави проверка за колизија со методот `CheckForCollision` од класата `GameScreen`.
```c#
        private void MoveBlob(object sender, EventArgs e)
        {
            UpdateDirection();
            MoveBlobInDirection(currentDirection);
            gameScreen.CheckForCollision();
        }
```
### `CheckDirection`
Со CheckDirection се прави проверка за дали движењето во насоката direction е дозволено. Дозволена е секоја акција при кое нејзино преземање, EvilBlob:
1. Hе излегува надвор од границите на лавиринтот
1. Hе се наоѓа во иста позиција со препрека од лавиринтот
```c#
        private bool CheckDirection(int direction)
        {
            int x = xCoordinate;
            int y = yCoordinate;
            switch (direction)
            {
                case 1: y--; break;
                case 2: x++; break;
                case 3: y++; break;
                case 4: x--; break;
            }
            if (x < 0 || y < 0 || x > 19 || y > 19) // proverka za 1. Hе излегува надвор од границите на лавиринтот
                return false;
            if (gameScreen.maze.Matrix[y, x] !=1) // proverka za 2. Hе се наоѓа во иста позиција со препрека од лавиринтот
                return true;
            else
                return false;
        }   
```