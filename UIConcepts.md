### Concepts of UI Architecture

Visual representation is built using basic elements:

 * Panel (have a ''layout'' - aligned, stacked, hbox/vbox, NWES (a.k.a LRBT), with absolute positioning & s.o.; can have a header and footer; everything inside is components and/or panels)
 * Component (button, label, input, icon...)

Nothing else, Desktop is a panel with icons as components and with optional panels at sides (so it must have the ability to stick other panels also, not just fit).

Some simple language to build panels, API (as a server, to fit in the UI communication scheme) and GUI Builder must be provided.

Language, for example (or Pythonic, w/o brackets):

```
[panel Desktop nwse desktop.png
   [icon 32. 16. stretch icon.png] # w/h - 32, t/l - 16
   [icon 32. 16 64 stretch icon.png] # w/h - 32, t - 16, l - 64
   [panel LeftBar vbox 
     [icon 32. 16 icon.png]
   ]
   ...
]
```

Example from Qt Declarative QML:

```
import Qt 4.6

Rectangle {
    id: container
    property string label
    signal clicked
    radius: 5; border.color: "black"
    color: mouse.pressed ? "steelblue" : "lightsteelblue"
    gradient: Gradient {
            GradientStop { position: mouse.pressed ? 1.0 : 0.0; color: "steelblue" }
            GradientStop { position: mouse.pressed ? 0.0 : 1.0; color: "lightsteelblue" }
    }
    MouseRegion { id: mouse; anchors.fill: parent; onClicked: container.clicked() }
    Text { anchors.fill: parent; text: container.label; anchors.centerIn: parent }
}
```

### Talks

про разрешение уи в сантиметрах:
design sketches made for 3 main resolutions:
  * 900x900 for big-resolution desktops found in big computers
  * 600x600 (or 800x600) representing medium-resolution mobile devices
  * 480x320 and 320x480 for low-resolution mobile devices in landscape and portrait orientations

Berkus: концепты UI:
  * http://metta.exquance.com/browser/docs/exocortex.txt
  * http://metta.exquance.com/browser/docs/contacts_and_contexts.txt
  * http://metta.exquance.com/browser/docs/login-screen.pdf

top right corner: sync indicator
  * when green, system is currently synced to disk and even if you forcedly power off it will recover to current state (persistent)
  * when yellow, system is syncing to disk to a new snapshot. if power aborts during this operation system will resume to previous snapshot
  * when amber, there are pending modifications not yet synced to the disk
  * when red, system experienced a problem syncing to disk, only previous snapshot is available

Вот такая хренька должна быть доступна в UI для автоматизации задач, вместо cmdline:
  * [Lily Tutorial 1](http://www.vimeo.com/625084)

### Links

 * [Architecture Draft](http://dabbleboard.com/draw?b=Guest244198&i=0&c=9a9fdedbd6bd3aa9c3216e1e21e205523d9275f6)
 * [Menu Sketches](http://dabbleboard.com/draw?b=berkus&i=9&c=1239473d17a1e19c6a718af49d3ac381db0c7f8f)

#### Concepts, Modern & Future OS

 * [Pie menus in D&D](http://www.crunchgear.com/2010/02/10/hands-on-dd-on-the-microsoft-surface/)
 * [Qt: A Lighthouse with windows](http://labs.trolltech.com/blogs/2010/02/10/a-lighthouse-with-windows/)

 * [enso](http://www.humanized.com/enso) + [quicksilver](http://www.youtube.com/watch?v=EBvFUhTqKK4)

 * [madfire:TangibleInterfaces](http://wiki.madfire.net/TangibleInterfaces)
 * [madfire:ZoomingUI](http://wiki.madfire.net/ZoomingUI)
 * [Locus OS Concept](http://www.youtube.com/watch?v=1IxG6Su__n4)
 * [Slicker](http://slicker.org/index.php?page_id=107&language=en) ([Usability PDF](http://slicker.org/setup/files/usability.pdf)) -- note: use wayback archive or find the pdf in local saves.
 * [10/GUI](http://www.techcrunch.com/2009/10/13/10gui-one-very-slick-desktop-multi-touch-concept-video/)
 * [Xanadu UI Model](http://xanadu.com/zigzag/fw99/XUmodel.html)
 * [IPad Application Design](http://mattgemmell.com/2010/03/05/ipad-application-design), [Nexus vs IPhone](http://www.macworld.com/article/146788/2010/03/nexus_one_iphone.html)
 * [Future OS (File System) by Hyperworlds](http://hyperworlds.org/futureos.html)
 * [WinPhone 7 Series OS](http://www.wired.com/gadgetlab/2010/02/microsoft-phone/), [Microsoft Courier OS](http://www.youtube.com/watch?v=pFQWc79TYcU)

 * [Archy](http://en.wikipedia.org/wiki/Archy)
 * [Remem](http://www.remem.org/)
 * [low-level, GPU memory management](http://lwn.net/Articles/257417/)

#### Principles & Rules
 
 * [no modality](http://humanized.com/weblog/2008/07/18/designing-without-modal-overlays/)
 * [10 outdated UI elements](http://www.engadget.com/2010/01/21/editorial-10-outdated-elements-of-desktop-operating-systems/)
 * [mozilla way of touching](https://wiki.mozilla.org/Mobile/UI/Designs/TouchScreen/Proposal8)

#### Existing architectures

 * [Mac OSX Quartz & Aqua concept](http://arstechnica.com/apple/reviews/2000/01/macos-x-gui.ars/2)
 * [Mac OSX 10.4 architecture](http://arstechnica.com/apple/reviews/2005/04/macosx-10-4.ars/13)
 * [new XOrg architecture](http://www.freesoftwaremagazine.com/columns/the_new_xorg_features)
 
 * [DRM Architecture](http://archive.netbsd.se/view_attachment.php?id=7707980.96719)

 * [doc@trolltech.com](http://doc.trolltech.com)
 * [Qt Declarative UI](http://labs.trolltech.com/blogs/2009/05/13/qt-declarative-ui/)

#### Rendering libraries

 * [AGG](http://www.antigrain.com/)
 * [DirectFB](http://www.directfb.org/)
 * [Gallium 3D](http://wiki.freedesktop.org/wiki/Software/gallium)
 * [Cairo](http://en.wikipedia.org/wiki/Cairo_%28graphics%29)
 * [AmantiVG (2D)](http://www.amanith.org)

Resume:

 * Large targets are good 
 * It is much better when there is a minimum of things on your screen (even hidden from user) [+](http://habrahabr.ru/blogs/design/81564)
 * fingers ane not good at clicking

### Drafts

#### Windows Shelf

The main idea of the shelf variant is to make the actions with choosing windows similar to taking books from bookshelf.

So, desktop is a concept of horizontal windows stack: any count of minimized (shown as backstrips of books) windows - right shelf, then the opened current window (or several) (a blank list or list with text - "opened book"), and then, again, any count of minimized windows - left shelf. When working with single application, shelves are hidden. When user needs to open one of background applications, he opens a shelf with mouse (ring or little finger for multi-touch), then selects a required window, looking at titles like on backstrips, then clicks it (tips it with any finger), so window is expanded (or stacked near the existing window if multi-window mode is on).

Основная идея - в представлении активных окон (и действий с ними) в виде, схожем с книжной полкой.

Таким образом, рабочий стол представляет из себя горизонтальную стопку активных окон: любое количество свёрнутых (показанных в виде корешков книг) окон - правая полка, затем текущее открытое окно (или несколько) (чистый лист или лист с тектом - "открытая" книга), а затем снова любое количество свёрнутых окон - левая полка. Во время работы с одиним приложением, полки скрыты. Когда пользователю нужно открыть одно из фоновых приложений, он открывает полку кликом мыши (вытягивает мизинцем или безымянным пальцем в случае мультитача), затем выбирает нужное окно из представленных "корешков", кликает по нему (или выбирает пальцем), окно автоматически перемещается к краю полки и разворачивается на весь рабочий стол (или становится рядом с существующим окном в режиме с несколькими окнами). 

![the shelf](https://raw.github.com/berkus/metta/master/docs/metta-ui-02-shelf-small.jpg)

Drawbacks:

 * User needs to remember in what shelf (left or right) his window is located. If there will be a way to make him easily know where window is, the problem will be solved.
 * If there is a big number of windows in the shelf, user need to pull it through the screen.
 * Desktop becomes visually vertical (or even non-free), seems there is no space at the left or right for zoom or another actions because of shelves. (may be it is no matter if shelves will be hidden when user works with opened applications)

#### Events

Events are stacked vertically, as an opposite to horizontal shelves. There is a concept of endless events queue, which is divided in two parts: read events and unread events. When event appears, it is attached to the top side of window (from this moment, the most recent event is nearest to the top of the window, the events that appeared previously are moved up and then are hidden from desktop). When event is matched as read (touched with mouse or finger), it moves to the bottom of the window and previous event becomes most recent at the top, so user can see the full history. To see the full list of events (read or new), user moves current window down or up (with palm, for example) according to what he wants to see - so window is not fully visible, but the required part of events queue is seen.

![events](https://raw.github.com/berkus/metta/master/docs/metta-ui-03-events-small.jpg)
