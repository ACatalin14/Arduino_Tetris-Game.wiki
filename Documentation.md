# Code overview

This is the place where I try to explain every line of code in as much detail as possible.  
For a brief description of the project, you can check the [README.md][README.md] file.

## The project's structure

The project is divided into 4 _.ino_ files:
* **Tetris.ino**: the main file which makes the game run as a whole;
* **Start.ino**: it takes the first part of the game, where the player must choose an option from the main menu printed on the LCD (_Play_ or _Exit_);
* **Play.ino**: it contains the game itself, all the logic needed to run the gameplay;
* **End.ino**: it takes the ending part of a game where the player is asked to give an input in order to return to the main menu, while a nice animation is played on the matrix.

## The main file _Tetris.ino_

### Used Libraries

* [**LiquidCrystal.h:**][LCD Library] used for working with the LCD;
* [**LedControl.h:**][LedControl Library] used for working with an 8x8 matrix;

### Constants

Arduino Pins:
* _LCD_CONTRAST_PIN_: the pin which controls the LCD's contrast;
* _JOYSTICK_X_PIN_: the pin which controls the joystick's VRx;
* _JOYSTICK_Y_PIN_: the pin which controls the joystick's VRy;
* _JOYSTICK_BUTTON_PIN_: the pin which controls the joystick's SW;  

Matrix related:
* _START_LINE (2)_: the corresponding line number for line #0 from our physical matrix to our _gameMatrix_ global variable;
* _FINISH_LINE (10)_: the corresponding line number for the inexistent line #8 from our physical matrix to our _gameMatrix_ global variable;
* _START_COLUMN (1)_: the corresponding column number for column #0 from our physical matrix to our _gameMatrix_ global variable;
* _FINISH_COLUMN (9)_: the corresponding column number for the inexistent column #8 from our physical matrix to our _gameMatrix_ global variable;

Input Settings:
* _DEBOUNCE_BUTTON_DELAY_: time interval in ms which tells us how rarely to check for input from joystick's button;
* _DEBOUNCE_JOYSTICK_DELAY_: time interval in ms which tells us how rarely to check for input from joystick's VRx or VRy;
* _JOYSTICK_HORIZONTAL_LEFT (1023)_: the VRx value when joystick is inclined to left-most (in my case, my joystick is reverted);
* _JOYSTICK_HORIZONTAL_RIGHT (0)_: the VRx value when joystick is inclined to right-most (again, my joystick is reverted);
* _JOYSTICK_VERTICAL_UP (0)_: the VRy value when joystick is inclined to up-most (my joystick is not like _the others_);
* _JOYSTICK_VERTICAL_DOWN (1023)_: the VRy value when joystick is inclined to down-most (why did I have to revert my joystick, again? Maybe nobody reads this);
* _JOYSTICK_THRESHOLD_: the sensitiveness of the joystick on the horizontal and vertical axis (needs a value between 0 and 1023).

### Global variables

* _gameState_: 
  * tells us the current state of the game, taking one of the values below:
    * **1**, the Start state, showing the _Main Menu_;
    * **2**, the Play state, where the _gameplay_ is actually happening;
    * **3**, the End state, where the _game is over_ and we ask for an input so that we can return to the _Main Menu_;
  * it dictates which loop functions to execute in the main loop of the program using a _switch_ block
* _lastGameState_:
  * it helps us at finding out if _gameState_ changed at any moment;
  * it will always keep the game state that was 1ms before;
* _score_:
  * the player's score at gameplay and printed at the end stage;
  * it is declared globally in this file so that it can be seen for sure by **Play.ino** and **End.ino**;
* _buttonState_:
  * tells us the current state of the joystick's button;
  * can take one of the values below:
    * **1**, the button is _UP_;
    * **0**, the button is pressed _DOWN_;
* _lastButtonState_: keeps the button state that was 1ms before;
* _lastDebouneButtonTime_: last time when the user changed _buttonState_;
* _horizontalState_:
  * tells us the current state of the joystick's VRx;
  * can take one of the values below:
    * **-1**, the joystick is inclined towards _LEFT_;
    * **0**, the joystick is not inclined on the horizontal axis;
    * **1**, the joystick is inclined towards _RIGHT_;
* _lastHorizontalState_: keeps the horizontal state that was 1ms before;
* _lastDebounceHorizontalTime_: last time when the user changed _horizontalState_;
* _verticalState_:
  * tells us the current state of the joystick's VRy;
  * can take one of the values below:
    * **-1**, the joystick is inclined towards _DOWN_;
    * **0**, the joystick is not inclined on the vertical axis;
    * **1**, the joystick is inclined towards _UP_;
* _lastVerticalState_: keeps the vertical state that was 1ms before;
* _lastDebounceVerticalTime_: last time when the user changed _verticalState_;
* _lcd_: this is our liquid crystal display;
* _ledMatrix_: this is our 8x8 physical matrix;
* _gameMatrix_: 
  * this is the matrix on which we are going to make all the changes needed so that the game can work properly
  * it is defined as follows:

        int gameMatrix[11][10] = {
            {1, 0, 0, 0, 0, 0, 0, 0, 0, 1},
            {1, 0, 0, 0, 0, 0, 0, 0, 0, 1},
            {1, 0, 0, 0, 0, 0, 0, 0, 0, 1}, // START_LINE
            {1, 0, 0, 0, 0, 0, 0, 0, 0, 1},	
            {1, 0, 0, 0, 0, 0, 0, 0, 0, 1},
            {1, 0, 0, 0, 0, 0, 0, 0, 0, 1},
            {1, 0, 0, 0, 0, 0, 0, 0, 0, 1},
            {1, 0, 0, 0, 0, 0, 0, 0, 0, 1},
            {1, 0, 0, 0, 0, 0, 0, 0, 0, 1},
            {1, 0, 0, 0, 0, 0, 0, 0, 0, 1},
            {1, 1, 1, 1, 1, 1, 1, 1, 1, 1} // FINISH_LINE
                ^                       ^
                START_COLUMN            FINISH_COLUMN
        };
  * you can see I have added **2 extra lines** above the start line (that being the place where new pieces of Tetris can spawn) and **one extra line** at the bottom representing the _"floor"_ of the matrix where all pieces descend; also there are **two walls** so that pieces can't exit the matrix by moving them to the left/right.

### Functions

* _setup()_: initializes the global variables with the right values and sets the seed for the game's randomness;
* _loop()_:
  * the main loop of the project;
  * based on the _gameState_ value, it chooses which stage loop to execute (_gameStartLoop()_, _gamePlayLoop()_, _gameEndLoop()_ );
  * if _gameState_ changed at any moment, then a _setup function_ will be executed first (_gameStartSetup()_, _gamePlaySetup()_, _gameEndSetup()_ ) and then the corresponding _loop function_;
* _lcdSetup()_: initializes _lcd_;
* _joystickSetup()_: initializes the joystick;
* _ledMatrixSetup()_: initializes _ledMatrix_;
* _gameClose()_: it is executed when the player selected _Exit_ from the _Main Menu_, and he/she "closed" the game;
* _checkButton( void (*onClickFunc)() )_:
  * each time we enter this function, we take a _reading_ from the joystick's button, and we compare it to the last state we read before
  * in case we found a different reading from the last time, **and** at least _DEBOUNCE_BUTTON_DELAY_ ms passed since the last click, we can check if the button was pressed entirely;
  * if yes (the button was pressed), we will execute the function given as a parameter;
* _checkHorizontalAxis( void (*onHorizontalTriggerFunc)(int) )_:
  * here we apply the same principle as above, but this time we will keep track of two states, instead of one, where we will give _onHorizontalTriggerFunc(int)_ a parameter depending on the state we are at a given moment;
  * if we detected a _LEFT_ event (the joystick was inclined towards _LEFT_), we will call _onHorizontalTriggerFunc(-1)_;
  * if we detected a _RIGHT_ event (the joystick was inclined towards _RIGHT_), we will call _onHorizontalTriggerFunc(1)_;
* _checkVerticalAxis( void (*onVerticalTriggerFunc)(int) )_:
  * this function is the same as the one above but applied for the **vertical** axis, where:
    * **-1** = DOWN;
    * **1** = UP.

## The menu file _Start.ino_

The _Starting stage_ of a game is all about printing on the LCD the main menu, where the player can choose between two options (_Play_ and _Exit_). If the player chooses _Play_, then the actual gameplay will start. Otherwise, the game will print an exit message on the LCD, so that there is no way returning back to the menu.

### Global variables

* _selectedOption_: 
  * keeps track of the option where the cursor is on;
  * can take one of the following values:
    * **0**, the _Play_ option is selected;
    * **1**, the _Exit_ option is selected;
* _changedOption_: 
  * it tells us whether we changed the menu's option;
  * at each game's iteration, it can be **TRUE/FALSE**.

### Functions

* _gameStartSetup()_:
  * when we open the main menu, this function initializes all variables with their proper values;
  * in this function we also turn off all the leds of the matrix and print the _Main Menu_ on the LCD;
* _gameStartLoop()_: 
  * this function is the one which merges all the input checking functions and the one that updates the LCD;
  * here we check if the joystick's button was pressed (so that we can change the game's state), if the joystick moved horizontally (so that we can change the option) and if we need to update the LCD;
* _changeStartState()_:  
  * a function which changes _gameState_ depending on the option selected from the menu;
  * it is given as a parameter to the function _checkButton()_;
* _changeMenuOption(int trigger)_:
  * a function which changes _selectedOption_ depending on the event given through _trigger_ and makes _changedOption_ = **TRUE**;
  * it is given as a parameter to the function _checkHorizontalAxis()_;
  * _trigger_ can take one of the following values:
    * **-1**, when the joystick was inclined to the _LEFT_;
    * **1**, when the joystick was inclined to the _RIGHT_;
* _checkMenu()_:
  * checks if we changed an option in the main menu using _changedOption_;
  * if yes, we update the LCD by changing the cursor position.

## The "actual gameplay" file _Play.ino_

Here we have the _Gameplay stage_, where we actually drive all the logic behind the game itself. Here we have our descending piece (_currentPiece_ variable) which can be translated horizontally, rotated, soft/hard dropped.  
Also, this is the place where we calculate the player's score and level, showing them on the LCD.

### The structure _Piece_
* it is used mainly for data compressing and it's used like a _singletone class_ - there is only one instance of this struct: _currentPiece_ (the descending piece on the matrix);
* the structure's definition is given below:
    
        struct Piece {
            int id;
            int shape[4][4];
            int boundingBoxSize;
            int row, column;
            int hasDescended;
            int rowsDescended;
        };

* _id_: it can take one of the following values:
  * **0** - the _dot_ piece;
  * **1** - the _I_-piece;
  * **2** - the _J_-piece;
  * **3** - the _L_-piece;
  * **4** - the _O_-piece;
  * **5** - the _S_-piece;
  * **6** - the _T_-piece;
  * **7** - the _Z_-piece;
* _shape[4][4]_: 
  * a small matrix which shows us how the piece's dots must be printed on the matrix;
  * for an _N_ x _N_ piece (N = 1,4), we will use the first N rows and N columns of the small matrix;
* _boundingBoxSize_: this is the dimension of our piece;
* _row_: the row of the upper-left corner of piece's bounding box;
* _column_: the column of the upper-left corner of piece's bounding box;
* _hasDescended_: **TRUE/FALSE**, tells us whether the piece has fully descended;
* _rowsDescended_:
  * number of rows descended by the piece in a full descending process;
  * if equal to **0**, then **Game Over**.

### Constants
    
* (TO DO)

### Global variables

* (TO DO)

### Functions

* (TO DO)

## The "game over" file _End.ino_

The _Ending stage_ of a game comes when it's **Game Over** for the player, he/she being forced to choose one unique option (using the joystick's button) in order to return to the main menu (_the Starting Stage_). Meanwhile, the cursor of the unique option will blink periodically and a nice animation will play on the unplayable matrix.  
The animation plays in 2 stages:
* **1st stage**: all the turned off leds will become on, one by one, from top to bottom and from left ro right. Each led will turn on after a constant interval of time from when the last led would have turned on;
* **2nd stage**: turn off the leds which have been turned on in the 1st stage.

### Constants

* _LED_CHANGING_DELAY_: the time interval needed to pass from the last time a led was changed in order to change the next proper led;
* _BLINK_OPTION_DELAY_: the time interval needed to pass in order to print/erase the option's cursor on the LCD.

### Global variables

* _lastChangedLedTime_: last time when we have changed a led;
* _turnOnLeds_: **TRUE/FALSE**, dictates the animation's stage:
  * **TRUE** - 1st stage;
  * **FALSE** - 2nd stage;
* _gameMatrixLive[8][8]_:
  * the actual matrix that will always be shown on the physical matrix;
  * in the _Ending Stage_ of the game, _gameMatrix_ variable will change no more. Meanwhile, _gameMatrixLive_ will be the one that dictates how to control the led matrix;
* _currentLedNumber_:
  * takes values between **0 - 63**;
  * tells us the current led to check for turning on/off;
* _lastBlinkTime_: last time when the option's cursor blinked (printed/erased from the LCD);
* _arrowOnScreen_: takes one of the values below:
  * **TRUE**, if the option's cursor is printed on the LCD;
  * **FALSE**, if the option's cursor is erased from the LCD;

### Functions

* _gameEndSetup()_:
  * when the gameplay ends, this function initializes all variables with their proper values, and assigns the appropiate values from _gameMatrix_ to _gameMatrixLive_;
* _gameEndLoop()_:
  * here we play the animation for the matrix, check for input from the user, and blink the option's cursor;
  * the idea is to iterate _currentLedNumber_ until it reaches the max value **(64)**. After that, reset its value to **0** and alternate the value of _turnOnLeds_ (we ended a stage of the animation);
  * we make use of the old _gameMatrix_ in order to look for the leds we are interested in turning on/off because we want all pieces that led to **the Game Over** to stay turned on (so we skip them while checking for changing leds);
* _changeEndState()_: 
  * changes the _gameState_ value to **1** (_Starting state_);
  * given as a parameter to _checkButton()_;
* _blinkOption()_:
  * prints/erases the option's cursor on/from the LCD when _BLINK_OPTION_DELAY_ ms passed from the last erasing/printing, based on the _arrowOnScreen_ value;
  * updates _arrowOnscreen_ value.

[README.md]: https://github.com/ACatalin14/Arduino_Tetris-Game/blob/master/README.md
[LedControl Library]: https://github.com/wayoda/LedControl
[LCD Library]: https://www.arduinolibraries.info/libraries/liquid-crystal