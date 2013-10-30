Solitaire XNA example application demonstrates how to develop the well-known card game with 2D card textures for Windows Phone using XNA Game Studio. This game example has been implemented with several different technologies, the last of these being this XNA version. The example was initially implemented with [Symbian C++](http://www.developer.nokia.com/info/sw.nokia.com/id/a544fb72-c335-42c2-9707-8d1abeb332e0/S60_5th_Edition_Solitaire_Game_Example_v1_1_en.zip.html) in March 2009. This Windows Phone implementation has been rewritten based on the [Qt implementation of the example](https://github.com/nokia-developer/solitaire-qt).

![Screenshot](https://github.com/nokia-developer/solitaire-wp/raw/master/doc/screenshots/xnasolitaire_2.png)

See the game in action here: http://www.youtube.com/watch?v=igvCgCTQNW8

## Rewriting story

The Solitaire game example has published before on the Symbian C++ and Qt platforms. Now it was time to implement the game on the Windows Phone. C Sharp is like Java or Qt. It is easy for a Qt developer to get into. You can find Windows Phone tutorials here: http://msdn.microsoft.com/en-us/ff380145

The Solitaire game logic is quite simple, it only has one method that must be ported into C Sharp.

General high level functionality that must be implemented on all platforms:

* Loading 2D card textures with [ContentManager](http://msdn.microsoft.com/en-us/library/microsoft.xna.framework.content.contentmanager.aspx)
* Detecting touch events with [TouchPanel](http://msdn.microsoft.com/en-us/library/microsoft.xna.framework.input.touch.touchpanel.aspx)
* Drawing images on the screen with [SpriteBatch](http://msdn.microsoft.com/en-us/library/microsoft.xna.framework.graphics.spritebatch.aspx)

The biggest difference between platforms is that this version of Solitaire is implemented with Windows Phone [XNA Game Studio](http://create.msdn.com/en-us/education/gamedevelopment). With XNA Game Studio you can create games for Windows, Xbox 360, and Windows Phone 7. The XNA application runs on a [game loop](http://msdn.microsoft.com/en-us/library/bb203873.aspx) that runs at about 30 FPS. You have to handle all drawing and detect touch positions in that game loop.

### Class diagram

Cards are shuffled to different decks. The deck class is the base class for the other decks, which have some specific functionality. For example, the cards in the !TargetDeck are positioned accurately on top of each other.

![Class diagram](https://github.com/nokia-developer/solitaire-wp/raw/master/doc/ClassDiagram.png)

### Tombstoning

Windows Phone 7 executes one application at a time. When switching to another application, the current application is tombstoned = terminated.  The application state must be saved before termination to enable the user to later continue the game from the same position. Solitaire stores deck data on termination. When the user navigates back to a tombstoned application, the application is recreated and the current state is restored. Read more about [Windows Phone Execution Model](http://msdn.microsoft.com/en-us/library/ff817008%28v=vs.92%29.aspx).

When an application is to be tombstoned, a [Deactivated](http://msdn.microsoft.com/en-us/library/microsoft.phone.shell.phoneapplicationservice.deactivated%28v=vs.92%29.aspx) event is sent. An [Activated](http://msdn.microsoft.com/en-us/library/microsoft.phone.shell.phoneapplicationservice.activated%28v=vs.92%29.aspx) event is sent when an application is restored from tombstoned state back to running state.

Solitaire decks are stored in the application's private [Isolated Storage](http://msdn.microsoft.com/en-us/library/ff402541%28v=vs.92%29.aspx) using [XMLSerializer](http://msdn.microsoft.com/en-us/library/system.xml.serialization.xmlserializer.aspx). The serialised data class and member variables must be public.

### Optional changes

The base class for game components in the XNA framework is [GameComponent](http://msdn.microsoft.com/en-us/library/microsoft.xna.framework.gamecomponent.aspx), which provides a modular way of adding functionality to a game. If a component loads and draws graphics, the content derives from [DrawableGameComponent](http://msdn.microsoft.com/en-us/library/microsoft.xna.framework.drawablegamecomponent.aspx). It is good design to derive your game views from `DrawableGameComponent`.

A card in Solitaire XNA example is more like a struct that only contains card position and texture. The card could be derived from `DrawableGameComponent` if wanted.
