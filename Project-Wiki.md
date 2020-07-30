# Project Description:
For our senior project, my team and I decided to build a Harry Potter-themed bookcase, made specifically to house the seven Harry Potter books in the series. The bookcase had a animatronic sorting hat on top of it that opened and closed its mouth whenever you took a book out of the case. It also had a mechanical door that could be opened with the wave of a wand to reveal the books.

_**[Click here to see a video of the entire project!](https://photos.app.goo.gl/PZ7eMJvss7koSR496)**_

![](https://lh3.googleusercontent.com/yCzwlJMaQR_avSG8lABZh95ddi1Mw9clULs2GFz03SG_rTryemxqvdU3vwTjmXcz577SdDP3U2RQ3d4zsdLGaqGaVnSuXdmnW2Nsz7ddk5pk_x_37KlT0Uh5cbRntyK6iLLLvyBnbw=w800)

![](https://lh3.googleusercontent.com/5DY5brflYU6gyG96JluaosF6Jtw9FkjtX-6RRI3V5wFgmSSLljEy0loVbp99aTtRCJBtNWWNnE524FDByjMw71Yn-SM0WO3ufvW65YXYpvP8dnklAuU4a12CbCSfwzcZdfby-Y10VA=w800)

# Project Breakdown:
The bookcase had 5 major parts: the **hat**, the **door**, the **wand**, the **shell**, and the **bookcase** itself.

> ### Animatronic Sorting Hat:
The animatronic sorting hat was built using 3D-printed parts that I designed myself using Creo Parametric. I originally designed the hat to move in three parts: the tip of the hat would wiggle back and forth, the eyes of the hat would be able to open and close, and the mouth would also be able to open and close. Unfortunately, with time constraints we decided to only attach motors to the mouth. Each section of the hat is held together using hinges, so that they would be able to move in a controlled path. I like to call this the hat's "skeleton" because that's essentially what it is.

The mechanics of the hat are inspired by [this website.](https://create.arduino.cc/projecthub/jegatheesan/full-animatronic-sorting-hat-with-custom-software-22-433c8f) I basically used the same concept, except I designed and printed the attachments to the motors.

I used [these motors](https://www.towerpro.com.tw/product/mg996r/) in order to open and close the mouth. In retrospect, I realize that these motors have excessive torque to just be able to lift the plastic pieces of the hat skeleton, but at that time I didn't know how to read torque values for servo motors, and they were pretty cheap on Amazon.

I used an [Arduino Nano](https://www.arduino.cc/en/pmwiki.php?n=Main/ArduinoBoardNano) to process logic, and my original plan was to connect the servo motors directly to the Nano in order to control them, but after experimenting and causing my Nano to constantly short out, I realized that I needed a separate power source, so I bought a [Servo Motor Controller](adafruit.com/product/815) to control the motors instead. For power, I bought an AC/DC adapter that converted the voltage to 6 volts, and soldered it to the power pins on the servo controller.

In order to make the hat look authentic to the one in the movie, we made a "skin" for it using synthetic leather.

![](https://lh3.googleusercontent.com/pjfTCY2STSEhgIvNFCu0p62ygn-kDtxQA5m_Q_QLe_xwP4WbAFDe96nGKvuq1V4KG6fpV7ckYJIuXbh7DX-qesyv-B5-4hVtxmANwpddmAjpz_PAYWWEOdXrF6zaTPGa09l7ymgVyg=w500)

![](https://lh3.googleusercontent.com/9HzA2vI940ZDDEXj5KgnmVRa6TvIwuWkmLJK6RGWd5EDtLUnhx_k2sHuFlMm26XAOJ3V6FVoQDEpU0r3Ab2yarbeWC8S-dUGhqA8eWdwqkqD6tEJyzqAgSVZaFdl-CmwlcsMUQCA-Q=w500)

_**[Click here for a video I took of the hat's skeleton moving!](https://photos.google.com/share/AF1QipNSHiOPa8kuVZDUVvJgVQgUaLxZUpX-1neAOUOWOl-scryFsyGw0QY8fi8Mlnp_lQ/photo/AF1QipNDar8Nd4fiy7PqGx_iYiQj5MX51vqQOR1Z4lFH?key=VHBvUnBzdU1BMWg4NnFqT284ZHJkaFFrS0ZmN3ZB)**_

_**[Click here a video of the hat moving with the leather on!](https://photos.google.com/share/AF1QipM8bv7BPrX7BAo_1LJaQPCtaP1R43EVMpEbfMsL3JuCYMTqaV8puldAQckmxrzeBg/photo/AF1QipNAdqioX7nqFhB5RcuaKSNsP2ie3_dJVwo4p1Zi?key=NzkwSWVOQWJfZDA0N0trNTVIdWpJamdMa0FwNXdn)**_

> ### Mechanical Door:
The mechanical door consists of four planks of wood attached to a chain and sprocket system, similar to how a garage door works, except the chain drives are on either side of the door instead of the middle. My teammate designed the track for the chain, so that the chain would stay in one place. 

The chain is driven by two [Continuous Rotation Servo Motors](https://www.amazon.com/American-Robotic-Supply-Continuous-Rotation/dp/B01MSAIL3D/ref=sr_1_3?crid=1FO3TKYX01FN8&dchild=1&keywords=continuous+rotation+servo&qid=1591033495&sprefix=continuous+rotai%2Caps%2C511&sr=8-3), one for each chain drive.

We had originally used K'nex roller coaster chain in order to pull open the doors, and I designed special sprocket attachments for the servos, but they proved to be troublesome because the chain was attached vertically, which was in the same direction as the tension force that was caused by the strain of the chain drive. This means that the chains were easy to break or become unlinked, and it made it harder to drive the door. As a solution, I bought [Vex Robotics Chain](https://www.vexrobotics.com/hs-sprockets-and-chain.html) instead, which proved to be an improvement since each chain link attaches horizontally instead of vertically. I also took the STL files provided by Vex for their sprockets and modified them to so that they could attach to the servo motors.

![](https://lh3.googleusercontent.com/0sk5zji-Nv-0YVd-CnOOzh-id7SjLXRkI9cnUF9lixOfyESTgJ8tBdRduhrpZ4bYX6ZmcsJ5J4IecAS5fytD6xaYTBwr56Pwds-8W3_LzyYISgISiEvRDbzH3gJSGucR5aykog5pgQ=w800)

![](https://lh3.googleusercontent.com/5UgUXAebjIzhO6vwKaDNKH0yZmwDdbptANHyVLJJ4XlwEvMlEfHYVaRry-2TQ4am9xwxg3vrcvitJAMIcFrE60a2KUdkTBccifqIdOpt0Bo2bRzJg1t7vFz8heuzoTRZ9mjXxE3ngg=w800)

We also painted the mechanical door to look like a brick wall, a reference to the infamous scene in the series where Hagrid taps the brick wall with his magical umbrella to open the gateway to Diagon Alley.

> ### Infrared Wand:
The wand that triggered the mechanical door was built using 3D printed parts and an [Infrared Receiver and Emitter](https://www.adafruit.com/product/2167). The infrared receiver was attached to the bookcase in a certain area, and the wand had an infrared emitter in the top of it so that it could trigger the door. Much like how a remote control works, you just had to point your wand towards the receiver, and upon detection of the infrared light, the door would open and close. We later figured out that you could also trigger the door using any standard TV remote, since they used IR to communicate to the TV.

My original design for the wand was very bulky, because it used the IR emitter that came with the receiver, which was encased in a rectangular plastic casing for some reason, probably to hide the solder joints. I soldered the emitter to a coin cell battery pack that output 6 volts, and I threaded the handle and the shaft of the wand so that you could change the batteries and switch the battery pack on and off. However, it was a hassle to have to unscrew the handle in order to turn the wand off, and that wand ended up looking like a pipe rather than a wand, so I decided to redesign it.

Instead of using the bulky IR emitter, I decided to use an IR led, which allowed for a thinner wand since all I needed to hide was the wiring. I also soldered an SPDT switch to the circuit (I would've used an SPST switch, but I didn't have one at the time) so that you could turn the LED on or off without having to mess with the wand.

_**[Click here for a video of me testing the wand and the sensors!](https://photos.google.com/share/AF1QipNYUV9fb-Kh8wGfEHlh4gmXmtBn4ynAT8veRT3rY74zGR-TdIJ02zKmqzj2PwEEyQ/photo/AF1QipPrIakgK4_zkhhjcvCGUeFRlopVA5UqNMoxXRIo?key=RkFhdlVJdXhEQUtwa2t0Tm84azhYalpTLVg5U3Vn)**_

> ### Bookcase:
The bookcase was built using wood and staples. We measured each book (hardcover of course) and designed each slot to hold a specific book from the series, plus a little extra room so that people could actually take out the books. We also added holes in the back of each slot so that we could slide the sensors and wiring through.

In order to detect whether or not a book was pulled out of the bookcase, I used these [Force Sensitive Resistors](https://www.adafruit.com/product/166). The amount of resistance provided by these resistors depended on the amount of force applied to them, which allowed for pretty precise measurements for book detection.

![](https://lh3.googleusercontent.com/e_ar9eBlG9hDYCyYfnjSXAzV5P29XZ6e6ABmgMgvThArfxCu0cJTmzXpwNq8A2u7TXVrH3OGW-QJzfBqXMoO8kNaTSP9lQop2ZQAlvN_ssteXgUQl_guXtOl12nu41Myv_IAJWiTDg=w800)

> ### Shell:
The shell acted as a housing for the wiring and mechanics of the door. I call it the shell because it's basically just a box that the bookcase hides in. We added a hinged top so that the wiring could be accessed in case maintenance was required. We also sanded and hand-painted the entire box to get rid of any surface roughness so that it was safe for kids to use, and added a couple of Harry Potter-related pictures as well.

![](https://lh3.googleusercontent.com/CegUwr3qDyYyq7OT1K9TZpM93mvRv9zSadfkfON5KWdNNphTZBrtpktxZefkuNk3MSfKi72d4-yd-7o3bHSR6WCR8d2xX9fHlX_RNhlTvKvCMUVlfDkiCuZlbV5mQ3rzl7RK_kUvIA=w800)

![](https://lh3.googleusercontent.com/pWtlwe4LC1GCfdCDQQ058zCMyP1d46vna56JXJLoD9DHWINZwERs0B2yzVNRP2rNAeBQyQtZlhsGlfAqe-TPd57OJDR5WjmtfWTYB6uHX-p6a5FwjQGTsEpl-jQfCWj4yhK5CA9UQg=w800)

![](https://lh3.googleusercontent.com/LsCxq4J4Qzp9BPHf5l9KkaHKhYz5nskQYMfxtPlUhzJ0SmjCgElY1GBAuS3KUOUEWon5nvzGzOcPWdHjKHgoQ4weV0q_RjmNPA49jyoU0IRwqaqsSyUaMeZozVvXVJrWvb89WvJfCw=w800)

# Circuit Diagram:
This is the circuit diagram for the entire project. I used an Arduino Nano for logic, a Servo Motor Controller to provide power to the motors, and a [Multiplexer Breakout](https://www.sparkfun.com/products/13906) to be able to connect and read all of the Force-Sensitive Resistors.

![](https://api.circuit-diagram.org/document/store/render/ca1c084406bb45ae80f02c56f3e39d7d.svg?r=2)