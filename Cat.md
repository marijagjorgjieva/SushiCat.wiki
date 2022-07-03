Во **Cat** класата се содржат сите променливи, објекти и методи кои се потребни за контролирање на мачка карактерот: 
- **`CatImage`**: инстанца од класа `PictureBox`, претставува сликата која се поставува на GameScreen, a играчот ја контролира.
- **`Timer`**: со секое `TimerTick` мачката се движи во насоката `currentDirection`, доколку таа акција е дозволена
- **`xCoordinate`**: променлива која означува Х координата на локацијата на карактерот кај матрицата на лавиринтот
- **`yCoordinate`**: променлива која означува Y координата на локацијата на карактерот кај матрицата на лавиринтот
- **`currentDirection `**: променлива која означува насоката на движење на карактерот
- **`gameScreen`**: инстанца од класа `GameScreen`, се користи за поставување на `CatImage` на `GameScreen`
```c#
        private PictureBox CatImage = new PictureBox();
        public Timer timer = new Timer();
        public int xCoordinate { set; get; } = 0;
        public int yCoordinate { set; get; } = 0;
        public int currentDirection { set; get; } = 0;
        private GameScreen gameScreen;

        public Cat(GameScreen gameScreen)
        {
            timer.Interval = 100;
            timer.Enabled = true;
            timer.Tick += new EventHandler(TimerTick);
            this.gameScreen = gameScreen;
        }
```
## Методи
### `SetImage`
Поставување на CatImage и додавање на контролите на gameScreen.
```c#
        public void SetImage()
        {
            CatImage.Image = gameScreen.menu.player.right;
            currentDirection = 0;
            xCoordinate = 360/40;
            yCoordinate = 280/40;
            CatImage.Location = new Point(360, 280);
            CatImage.Size = new Size(40, 40);
            gameScreen.Controls.Add(CatImage);
            CatImage.Name = "CatImage";
            CatImage.SizeMode = PictureBoxSizeMode.StretchImage;
            CatImage.BackColor = Color.Transparent;
        }
```
### `MoveCat`
Со повикување на методот `MoveCat`, `CatImage `се движи во насоката на параметарот direction, а воедно се променуваат и вредностите на променливите xCoordinate и yCoordinate. Се прави проверка за суши со методот `EatFood ` од класата `Sushi`, односно доколку има суши на локацијата на карактерот да биде изедено и да се ажурира текстот за информации од играта со со методот `UpdateLabel` од класа `GameInfo`, кој се провикува преку инстанца на класата која се чува во `gameScreen`.
```c#
       private void MoveCat(int direction)
        {
  
            if (CheckDirection(direction))
            {
                currentDirection = direction;
                ChangeImage();
                switch (direction)
                {
                    
                    case 1: CatImage.Top -= 40; yCoordinate--; break;
                    case 2: CatImage.Left += 40; xCoordinate++; break;
                    case 3: CatImage.Top += 40; yCoordinate++; break;
                    case 4: CatImage.Left -= 40; xCoordinate--; break;
                    
                }
                gameScreen.sushi.EatFood(xCoordinate, yCoordinate);
                gameScreen.gameInfo.UpdateLabel();
            }     
        }
```
### `TimerTick`
Со секое повикување на методот `TimerTick`, мачката се придвижува во насоката `currentDirection `, а воедно се прави проверка за колизија со методот `CheckForCollision` од класата `GameScreen`. 
```c#
        private void TimerTick(object sender, EventArgs e)
        {
            MoveCat(currentDirection);
            gameScreen.CheckForCollision();
        }
```
### `CheckDirection`
Со `CheckDirection` се прави проверка за дали движењето во насоката direction е дозволено. Дозволена е секоја акција при кое нејзино преземање, мачка карактерот:
1. Hе излегува надвор од границите на лавиринтот
2. Hе се наоѓа во иста позиција со препрека од лавиринтот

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

            if(x<0 || y < 0 || x>19 || y>19) // proverka za 1. Hе излегува надвор од границите на лавиринтот
                return false;

            if (gameScreen.maze.Matrix[y, x] != 1) // proverka za 2. Hе се наоѓа во иста позиција со препрека од лавиринтот
                return true;
            else
                return false;
        }
```
### `ChangeImage`
Со повикување на методот `ChangeImage`, сликата на `CatImage `се менува во зависност на вредноста на `CurrentDirection`.
```c#
        private void ChangeImage()
        {
            switch (currentDirection)
            {
                case 1: CatImage.Image = gameScreen.menu.player.up; break;
                case 2: CatImage.Image = gameScreen.menu.player.right; break;
                case 3: CatImage.Image = gameScreen.menu.player.down; break;
                case 4: CatImage.Image = gameScreen.menu.player.left; break;
            }
        }
```