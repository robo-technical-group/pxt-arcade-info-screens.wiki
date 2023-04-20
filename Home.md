# MakeCode Arcade Info Screens API

See [README.md](https://github.com/robo-technical-group/pxt-arcade-info-screens) for some code examples.

## Interfaces

- [`CursorOptions`](./CursorOptions)
- [`MovingSpriteOptions`](./MovingSpriteOptions)
- [`StringPrintOptions`](./StringPrintOptions)
- [`StringArrayPrintOptions`](./StringArrayPrintOptions)
- [`String2dArrayPrintOptions`](./String2dArrayPrintOptions)

## Enumerations

- [`FooterLocation`](./FooterLocation)
- [`SpriteDirection`](./SpriteDirection)
- [`SpriteMode`](./SpriteMode)
- [`SpriteType`](./SpriteType)

## `RotatingScreens` class

- [`constructor(string[], number?, string?[][], number?, string?, number?, string?[][], number?, number?, number?)`](./RotatingScreens.constructor)
- **Properties**
  - [`backImage`](./RotatingScreens.backImage)
  - [`canvas`](./RotatingScreens.canvas)
  - [`delay`](./RotatingScreens.delay)
  - [`footer`](./RotatingScreens.footer)
  - [`headlines`](./RotatingScreens.headlines)
  - [`midText`](./RotatingScreens.midText)
  - [`movingSpriteOptions`](./RotatingScreens.movingSpriteOptions)
  - [`nextTime`](./RotatingScreens.nextTime)
  - [`sequentialSprites`](./RotatingScreens.sequentialSprites)
  - [`titles`](./RotatingScreens.titles)
- **Public methods**
  - [`addHeadlines(string[])`](./RotatingScreens.addHeadlines)
  - [`addMovingSprite(Image)`](./RotatingScreens.addMovingSprite)
  - [`addMidText(string[])`](./RotatingScreens.addMidText)
  - [`addStaticSprite(StaticSpriteOptions)`](./RotatingScreens.addStaticSprite)
  - [`build`](./RotatingScreens.build)
  - [`clearMovingSprites`](./RotatingScreens.clearMovingSprites)
  - [`destroySprites`](./RotatingScreens.destroySprites)
  - [`rebuild`](./RotatingScreens.rebuild)
  - [`release`](./RotatingScreens.release)
  - [`refresh`](./RotatingScreens.refresh)
  - [`rotate`](./RotatingScreens.rotate)
  - [`setTitles`](./RotatingScreens.setTitles)
  - [`showScrollingSprite`](./RotatingScreens.showScrollingSprite)

## `OptionScreen` class

Inherits from `RotatingScreens`.

- [`constructor(string[], number?, string?[][], number?, string?[][], number?, boolean?, number?, number?)`](./OptionScreen.constructor)
- **Properties**
  - [`cursor`](./OptionScreen.cursor)
  - [`done`](./OptionScreen.done)
  - [`doneText`](./OptionScreen.doneText)
  - [`options`](./OptionScreen.options)
  - [`selections`](./OptionScreen.selections)
  - [`showNext`](./OptionScreen.showNext)
  - [`showPrevious`](./OptionScreen.showPrevious) 
- **Public methods**
  - [`addOption(string[])`](./OptionScreen.addOption)
  - [`getSelection(number?)`](./OptionScreen.getSelection)
  - [`moveCursorDown`](./OptionScreen.moveCursorDown)
  - [`moveCursorLeft`](./OptionScreen.moveCursorLeft)
  - [`moveCursorRight`](./OptionScreen.moveCursorRight)
  - [`moveCursorUp`](./OptionScreen.moveCursorUp)
  - [`select`](./OptionScreen.select)
  - [`setSelection(number?, number?)`](./OptionScreen.setSelection)

## `OptionScreenCollection` class

Inherits from `OptionScreen`.

- [`constructor(string[], number?, string?[][], number?, number?, number?)`](./OptionScreenCollection.constructor)
- **Properties**
  - [`currScreen`](./OptionScreenCollection.currScreen)
  - [`selections`](./OptionScreenCollection.selections)
  - [`selectionsAllScrens`](./OptionScreenCollection.selectionsAllScreens)
  - [`tabs`](./OptionScreenCollection.tabs)
- **Public methods**
  - [`addScreen(string, string[][], boolean)`](./OptionScreenCollection.addScreen)
  - [`getSelection(number?)`](./OptionScreenCollection.getSelection)
  - [`setSelection(number?, number?)`](./OptionScreenCollection.setSelection)
  - [`setSelectionForScreen(number, number? number?)`](./OptionScreenCollection.setSelectionsForScreen)

## `SplashScreens` class

Inherits from `RotatingScreens`.

- [`constructor(string[], number?, string?[][], number?, string?, number?, string?[][], number?, number?, number?)`](./SplashScreens.constructor)
- **Properties**
  - [`instructions`](./SplashScreens.instructions)
- **Public methods**
  - [`addInstructionsList`](./SplashScreens.addInstructionsList)
